## Intro
We have a number of different efforts going on to perform experiments in Zooniverse projects/applications. This wiki is an attempt to unify those endeavours in one place, and ideally to come up with a common infrastructure to meet the different needs.
 
## Goals
1. To create experimental infrastructure to support the work needed for our various grant projects
2. To run experiments and better understand our users, to increase participation and make improvements to our sites

## Constraints / Principles
1. Experiments must be able to run live on real Zooniverse users - so must be performant and robust
1. Any experimental components should not be too heavily tied to Ouroboros or Panoptes, and must be designed with the Panoptes-based future in mind.
1. Applications should require as little modification as possible to run an experiment.
1. All experimental splits, interventions, errors/fallbacks etc should be logged, so that results can be properly interpreted.
1. It should be easy to set up an experiment.
1. It should be easy to get data from experiments.

## Stakeholders & Team Members

Within the Zooniverse:
* Alex Bowyer: Scientist/Zooniverse Developer based in UK (Oxford/working remote). Assigned to MICO grant.
* Julie Feldt: Zooniverse Scientist in Chicago, assigned to Sloan grant
* Grant Miller: Zooniverse Community Manager, based in Oxford. Also assigned to SOCIAM project 
* Veronica Maidel: Data Scientist in Chicago, assigned to SoCS grant. 

Externally:
* MICO consortium: A consortium of academics and researchers in Germany, Sweden, UK and elsewhere in Europe. MICO stands for Media In COntext. The project website is [[here | http://www.mico-project.eu/]]. The grant is looking at ways of extracting contextual and meaningful information from different media types - text, images, video, metadata etc. Zooniverse is one of their "use case partners" which means we provide the real world setting & data for the testing and integration of their software platform.
* Sloan grant: please add details here
* SOCIAM: please add details here
* Syracuse: please add details here
* ... please add any other stakeholders here:

## Vocabulary

* split, A/B split, split point -
* intervention -
* agent - 
* cohort -
* event

## List of current, future and potential experiments

we can create a page for each experiment off here.

* [Serengeti] [MICO] [[HappyUserExperiment]] Show users more of the species they are most interested in. 
* [Serengeti] [MICO] Identify expertise, and match species to user expertise (positively & negatively)
* [Serengeti] [MICO] Identify weaker users and insert targeted training content
* [Serengeti] [Ox] Show users how the crowd voted, and/or how they voted, and observe the effect (+ or - ?)
* [Serengeti] [MICO] Identify clusters based on language use, and recommend content or users or subjects based on similarity
* [Syracuse] ...
* ... add others here ...

## System Design

This section is an attempt to unify our system designs...
Let's start with the different perspectives and see what we have, then how we can merge them.

## Technology/Components
### Zooniverse Experiment Server

* Source: https://github.com/zooniverse/ZooniverseExperimentServer
* URL: http://experiments.zooniverse.org/

.. add details here ...

### Geordi Analytics Server

* Source: https://github.com/zooniverse/geordi
* URL: http://geordi.zooniverse.org/

.. add details here ...

### Experimental Framework / Intervention Agents

* Source: https://github.com/alexbfree/Serengeti/tree/interesting-species-experiment-simplified
* URL: http://demo.zooniverse.org/micosplit [Ask Alex for details of how to use this]

.. add details here ...

## Discussions & Ideas

### Logging of experiment data

.. add details here ...

### Visualization of experiment data

.. add details here ...

### Enabling people to make their own experiments

.. add details here ...

### Add other discussion points here...

.. add details here ...