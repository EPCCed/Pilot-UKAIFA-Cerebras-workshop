---
title: "Downloading and converting the model"
teaching: 30
exercises: 15
---

::::::::::::::::::::::::::::::::::::::: objectives

- Download a pre-trained model.
- Convert the HuggingFace model to a Cerebras-compatible format

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How do I find pre-trained models?
- What models are compatible with Cerebras?
- Which models can be easily converted?

::::::::::::::::::::::::::::::::::::::::::::::::::

**NOTE**: For the running of the workshop, it might be fun to 
have some of the attendees re-train Llama2 and some retrain 
Llama3 -- that could help promote the message around benchmark 
ingestion.

## Downloading the Model

Here we get the pre-trained 'out of the box' model, in this 
case we will use Llama2.
At this stage you'll need to have your HuggingFace account 
set up and a token for authentication.
If you haven't done so before you can find information on 
HF login [here](https://huggingface.co/docs/huggingface_hub/main/en/quick-start#login-command). 

Llama3, which is also supported in the Cerebras Modelzoo, 
was released after the dataset and likely was pre-trained 
on the test data we want to evaluate, so Llama2 offers a 
fairer baseline. 

Let's create `download_model.py` we can run to download the 
model from HuggingFace in the Cerebras session, replacing 
`<your-home-dir>`: 

```python
# download_model.py file
#   You may need to 'pip install huggingface_hub' before 
#   running this bit if not installed yet

from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="meta-llama/Llama-2-7b-hf",
    local_dir="<your-home-dir>/finetuning_llama2/from_hf",
    local_dir_use_symlinks=False,
    ignore_patterns=["*.pth", "*.gguf"],  # Skip non-HF formats
)
print("Download finished!")
```

This model requires hugging face authentication:

```bash
pip install huggingface_hub
hf auth login
# Follow the instructions
```

Other methods are available, you can read about them in the 
Hugging Face [quick start](https://huggingface.co/docs/huggingface_hub/main/en/quick-start#login-command).

To find more information on the models compatible with the 
modelzoo tools you can check the 
[cerebras documentation pages](https://training-docs.cerebras.ai/rel-2.10.0/model-zoo/models/nlp/llama#llama-2)
and look through the available configurations under 
`modelzoo/src/cerebras/modelzoo/models/`.

Run it:

```bash
mkdir -p ~/finetuning_llama2/from_hf
python download_model.py

# Verify essential files

ls -lh ~/finetuning_llama2/from_hf/

# after you should see:
#  *  config.json
#  *  pytorch_model-*.bin
#  * tokeniser files
#  * etc.
```

The file `~/finetuning_llama2/from_hf/config.json` will 
have important information and paramters of model that we 
will need later on (`vocab_size`,layer structure info, etc.).

## Convert HuggingFace checkpoint to Cerebras format

Next we'll use the ModelZoo tools to convert the model 
weights we just got from hugging face to a format that 
Cerebras can use.
The Llama2 model we download is separated into 'shards' 
(separate files) with a `.json` file that the tool can use 
to piece it back together (something like 
`pytorch_model.bin.index.json`).

```bash
# below we indicate cs version 2.9 even though you've 
# probaly seen that this cs version is 2.10 this is because 
# the converter tools seeminlgy haven't  been updated, but 
# the 2.9 format works just fine

cszoo checkpoint convert \
  --model llama \
  --src-fmt hf \
  --tgt-fmt cs-2.9 \
  --config ~/finetuning_llama2/from_hf/config.json \
  --output-dir ~/finetuning_llama2/from_hf/ \
  ~/finetuning_llama2/from_hf/pytorch_model.bin.index.json
```

Check that the `*to_cs-2.9.mdl` model was produced successfully:

```bash
ls -lh ~/finetuning_llama2/from_hf/*.mdl
```

:::::::::::::::::::::::::::::::::::::::: keypoints

- Models can be downloaded via CLI from HuggingFace
- The downloaded files include the pre-trained model as well as information about the architecture and configuration of the model.
- Cerebras provides tools to convert certain families of models 

::::::::::::::::::::::::::::::::::::::::::::::::::
