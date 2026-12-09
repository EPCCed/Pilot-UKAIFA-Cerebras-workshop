---
title: "Download and pre-process the dataset"
teaching: 30
exercises: 20
---

::::::::::::::::::::::::::::::::::::::: objectives

- Download a dataset that can be used for model fine tuning
- Understand the Cerebras tools for data preprocessing

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- What common tools are used to find and download datasets?
- What format should the datasets be in to use for fine tuning on Cerebras?
- What formats are supported by the Cerebras tools?

::::::::::::::::::::::::::::::::::::::::::::::::::

## Download and Format the Dataset

In this step we will download the maths dataset we will 
fine tune and use to test later.
We will also change the question and answer pairs to a 
format that Llama2 can process which expects a 
prompt-completion pair.
This is also the step where we split the training and 
testing data.


Create a `download_data.py` file:

```python
# download_data.py file

from datasets import load_dataset
import json
import os

# Note: We are using the "raw" version as it has not yet 
# been tokenised
base = "finetuning_llama2/gsm8k_raw"

for split in ["train", "valid"]:
    os.makedirs(f"{base}/{split}", exist_ok=True)

dataset = load_dataset("gsm8k", "main")

# Note: The test set is stored in dataset["test"]
tv = dataset["train"].train_test_split(test_size=0.1, seed=42)

# for fine tuning here we don't need the gsm8k test dataset. 
# We will leave it untouched and use only for evaluation at 
# the end. We can instead split the training set once more 
# into a train and validation 90/10 split for the fine 
# tuning process.
# 
# The train_test_split tool assigns 'test' as split name as 
# well, so we rename it to 'valid'

print(f"Train: {len(tv['train'])}, Valid: {len(tv['test'])}")

def save_jsonl(data, path):
    with open(path, "w") as f:
        for item in data:
            record = {
                "prompt": f"Question: {item['question']}\nAnswer:",
                "completion": f" {item['answer']}",
            }
            f.write(json.dumps(record) + "\n")

save_jsonl(tv["train"],       f"{base}/train/data.jsonl")
save_jsonl(tv["test"],        f"{base}/valid/data.jsonl")
print("Done!")
```

Run the download script!

```bash
python download_data.py

# You should see the `finetuning_llama2/gsm8k_raw/[train,valid]`
# populated now.
```

## Pre-process the data into HDF5 format

Next we can tokenise and convert the data to the format 
expected by ModelZoo.

This process uses the ModelZoo tools and is configured via 
a `.yaml` file.

Let's create `data_preprocess.yaml`, replacing 
`<your-home-dir>` with your home directory path:

```yaml
# data_preprocess.yaml file
setup:
  data:
    type: "local"
    source: "<your-home-dir>/finetuning_llama2/gsm8k_raw/train"
  mode: "finetuning"
  output_dir: "<your-home-dir>/finetuning_llama2/train_data"
  processes: 4

processing:
  huggingface_tokenizer: "meta-llama/Llama-2-7b-hf"
  max_seq_length: 1024

  read_hook: "cerebras.modelzoo.data_preparation.data_preprocessing.hooks:prompt_completion_text_read_hook"
  read_hook_kwargs:
    prompt_key: "prompt"
    completion_key: "completion"
```

Above we point it to the training data, specify a tokeniser 
(this time from hugging face, but I believe we could also 
point it to the local tokeniser configuration we 
downloaded?), and the data reading 'hook' which picks up 
the data we organised into prompt/completion pairs and 
saves them in the way the fine tuning code expects.
You can see the available hooks and what the one we chose 
does in `modelzoo/src/cerebras/modelzoo/data_preparation/data_preprocessing/hooks.py`.

To find a reasonable number for the maximum sequence length 
we need to look at the dataset itself.
If you followed the previous tutorials that use this 
dataset you could check the maximum length of the tokenised 
question/answers and choose a safe number, but another 
useful tool here is the `gsm8k` page on hugging face, where 
it shows the distribution of lengths of q's and a's.

We have specified only the training source and output 
directory, so we'll need to run it **again** for the 
validation data, changing those values for the second run.

```bash
cszoo data_preprocess run --config data_preprocess.yaml

# Edit the yaml file changing  source: "...train->valid" 
# and output_dir: "...train_data->valid_data" then:

cszoo data_preprocess run --config data_preprocess.yaml
```

To explore the generated h5 files we can use `h5py`, we can 
check the format, data shape, etc:

```python
import h5py, glob
# this will pick up only one of the .h5 files, if there's 
# other chunks you can specify the exact path to explore 
# those.

import h5py, glob, pathlib

home_dir = pathlib.Path.home()
f = sorted(glob.glob(f'{home_dir}/finetuning_llama2/train_data/*.h5'))[0]
with h5py.File(f,'r') as h:
    print('keys:', list(h.keys()))
    print('attrs:', dict(h.attrs))
    print('chunk data shape:', h['data'].shape)
```

The `cszoo` tool also generates a 
`finetuning_llama2/train_data/data_params.json` file with a 
lot of these parameters that will be useful for setup later.

:::::::::::::::::::::::::::::::::::::::: keypoints

- HuggingFace provides a good interface to search for datasets and provides tools to download, split, etc.
- Cerebras libraries include tools for various tasks including fine-tuning via 'hooks'

::::::::::::::::::::::::::::::::::::::::::::::::::

