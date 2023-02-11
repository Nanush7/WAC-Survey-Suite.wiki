#### The structure described below **must** be followed for the suite to work properly.

**Definition:** A "section" is a group of questions related to a specific topic. Sections are only visible in the survey website, and won't be visible in the exported CSV file.

## Pre-section question
When required (read below), a "Pre-section question" must be included before a specific section. This question must have the following format: `<TOPIC_CODE>) Would you like to leave your feedback on this topic?` (answers should be "Yes" or "No"), where <TOPIC_CODE> is the number specified in the `modules/metadata.py` file. For example, a software section must be preceded by the following question: `5) Would you like to leave your feedback on this topic?`, where "5" is the topic code for the software topic.

## General Questions
This section must be the first one, and **must not** include a `Would you like to leave your feedback on this topic?` pre-section/question. General questions include personal questions, such as: age, country, amount of competitions, etc. Staff surveys should not include this section.

## Specific Questions
Specific questions must be ordered in relevant sections. All sections (other than "General Questions") must include a pre-section question.

## Final question/Open comment box
A final question like `Do you have any other feedback to share with the WCA that was not covered in any of the previous questions (...)?` must include a specific TOPIC_CODE (currently listed as "Other Comments" in the metadata.py file): `<TOPIC_CODE>) Do you have any other feedback to share with the WCA that was not covered (...)?`