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

## Code of Conduct

To make this as good a learning experience as possible for everyone involved we require all
participants to adhere to the [EIDF Terms and Conditions of Access](https://edinburgh-international-data-facility.ed.ac.uk/about/policies/terms-and-conditions).

Any form or behaviour to exclude, intimidate, or cause discomfort is a violation of the Course Code of Conduct. In
order to foster a positive and professional learning environment we encourage the following kinds of behaviours
throughout this course:

 - Use welcoming and inclusive language
 - Be respectful of different viewpoints and experiences
 - Gracefully accept constructive criticism
 - Focus on what is best for the course
 - Show courtesy and respect towards other course participants

If you believe someone is violating the Code of Conduct, we ask that you report it to the **NEED SOMETHING HERE**
who will take the appropriate action to address the situation.

## Course structure and method

Rather than having separate lectures and practical sessions, this course is taught following
[The Carpentries methodology](https://carpentries.org) where we all work together through material
learning key skills and information throughout the course. Typically, this follows the method of
the instructor demonstrating and then the attendees doing along with the instructor.

There are helpers available to assist you and to answer any questions you may have as we
work through the material together. You should also feel free to ask questions of the instructor
whenever you like. The instructor will also provide many opportunities to pause and ask questions.

## Feedback

Feedback is integral to how we approach training both during and after the course. In particular, we
use informal feedback activities during the course to ensure we tailor the pace and
content appropriately for the attendees and structured feedback after the course to help us improve our training
for the future.

You will be provided with the opportunity to provide feedback on the course after it has
finished. We welcome all this feedback, both good and bad, as this information in key to allow
us to continually improve the training we offer.

:::::::::::::::::::::::::::::::::::::::: keypoints

- We should all understand and follow the [EIDF Terms and Conditions of Access](https://edinburgh-international-data-facility.ed.ac.uk/about/policies/terms-and-conditions) to ensure this course is conducted in the best teaching environment.
- The course will be flexible to best meet the learning needs of the attendees.
- Feedback is an essential part of our training to allow us to continue to improve and make sure the course is as useful as possible to attendees.

::::::::::::::::::::::::::::::::::::::::::::::::::
