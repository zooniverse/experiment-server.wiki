# Happy User Experiment

One of the [[ZooniverseExperiments]]. Click here to go back.

## Contact Person

Alex Bowyer (alex.bowyer@zooniverse.org)

## Domain

Snapshot Serengeti

## The hypothesis:

Show users more of the species they like, and they will stick around longer and/or do more classification

## Infrastructure

Analytics events are logged in Geordi. This is analysed by either by the MICO Recommendation Engine, or by the User Profile Generator. User profiles are built up and logged in the geordi_agent database. The experiment framework makes decisions based on either the recommendation engine output, or the user profiles, and will either show the user random images or specially chosen known images of species that user likes. Experimental data are logged to the geordi-agent database.

## Status

This is mostly coded, analytics is live, split framework is written. The only missing piece is user profile generation and experimental data storage.