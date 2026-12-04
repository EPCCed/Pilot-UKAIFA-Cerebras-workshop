---
carpentry: swc
venue: online
address: ~
country: UK
language: English
latlng: ~
humandate: 27 to 31 July 2026
humantime: ~
startdate: '2026-07-27'
enddate: '2026-07-31'
instructor:
- Santiago Paredes Saenz
helper: ''
email: 'info@ukaifa.org.uk'
collaborative_notes: ~
eventbrite: ~
site: sandpaper::sandpaper_site
---

<h2>Description</h2>

The aim of this workshop is to teach attendees how to train
a model on the EIDF Cerebras CS-3 cluster, extract the weights
of the trained model, and run them on a system with different
architecture (in this case, the EIDF GPU Cluster).

This workshop expands on the
[Cerebras Model Zoo quick start tutorial](https://training-docs.cerebras.ai/rel-2.10.0/getting-started/fine-tune-your-first-model)
and specifically looks at fine-tune a model to perform a new
task.



<h2 id="general">General Information</h2>

<p id="requirements">
  <strong>Requirements:</strong> Participants must have a working laptop or 
  desktop computer with a Mac, Linux, or Windows operating system (not a 
  tablet, Chromebook, etc.) that they have administrative privileges on. They 
  should have access to a terminal (Mac and Linux users should have a terminal 
  installed by default; Windows users should get either 
  <a href="https://mobaxterm.mobatek.net/">MobaXterm</a> or 
  <a href="https://www.putty.org/">PuTTY</a>. They are also required to abide 
  by the <a href="https://www.archer2.ac.uk/training/code-of-conduct/">ARCHER2 Training Code of Conduct</a>.
</p>

<hr/>

::::::::::::::::::::::::::::::::::::::::::  prereq

## Computing experience

You should have used remote HPC facilities before. In particular, you should be happy with connecting
using SSH, know what a batch scheduling system is and be familiar with using the Linux command line.
You should also be happy editing plain text files in a remote terminal (or, alternatively, editing them
on your local system and copying them to the remote HPC system using `scp`).

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::  prereq

## Access to the Cerebras cluster

Your account should have access the Cerebras cluster.
More information and the steps to login can be found in the [EIDF Cerebras page](https://docs.eidf.ac.uk/services/cerebras/access/).

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::  prereq

## Access to the Llama2 model

To download the model you'll need a Hugging Face account and request access to the family of models.

* Both are free, but access to the models needs to be
  requested and approved (it shouldn't take too long,
  I got approved roughly 30 min after requesting).
* To apply go to the [model page in Hugging Face](https://huggingface.co/meta-llama/Llama-2-7b-hf)
  and you'll be prompted to create an account. 
  With the account set up you'll be able to request access to the Llama2 models.

::::::::::::::::::::::::::::::::::::::::::::::::::


:::::::::::::::::::::::::::::::::::::::  challenge

## Set up Cerebras Model Zoo

Throughout the tutorial we will use tools from the Model Zoo.
Login to the Cerebras cluster and setup it up.

_Hint_: The [EIDF Cerebras page](https://docs.eidf.ac.uk/services/cerebras/access/)
and [the Cerebras documentation](https://training-docs.cerebras.ai/rel-2.10.0/getting-started/setup-and-installation) can be a good resource here.

:::::::::::::::  solution

To set up Model Zoo for the first time:

```bash
git clone -b Release_2.10.0 https://github.com/Cerebras/modelzoo.git ./modelzoo
python3.11 -m venv modelzoo_venv
source modelzoo_venv/bin/activate
pip install --upgrade pip
pip install --editable ./modelzoo
```
:::::::::::::::::::::::::

When re-connecting to load the environment again:
```bash
source modelzoo_venv/bin/activate
```

::::::::::::::::::::::::::::::::::::::::::::::::::

<hr/>

:::::::::::::::::::::::::::::::::::::::::  callout

## Other useful resources

* You may also want to follow the
  [EIDF tutorials](https://getting-started-with-the-gpu-service-and-llms-fbe560.pages.eidf.ac.uk/#/?id=beginner39s-guide-to-eidf-navigating-the-gpu-service-and-kubernetes),
  and specifically the
  [EIDF tutorial on fine tuning models](https://getting-started-with-the-gpu-service-and-llms-fbe560.pages.eidf.ac.uk/#/train?id=eidf-by-example).
  * A lot of the concepts and tool setup build on top of
    those (kubernetes pods, persistent volume claims,
    volume mounts, etc.)
  * The [`train_gsm8k.md`](https://gitlab.eidf.ac.uk/epcc/ukaifa/-/tree/main)
    specifically has information about the dataset we will
    use and how the evaluation is made.

::::::::::::::::::::::::::::::::::::::::::::::::::
