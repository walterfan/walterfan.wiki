# Overview
Behavior-driven development

## Title
An explicit title.

## Narrative
A short introductory section with the following structure:

* As a: the person or role who will benefit from the feature;
* I want: the feature;
* so that: the benefit or value of the feature.

## Acceptance criteria
A description of each specific [scenario](https://en.wikipedia.org/wiki/Scenario_(computing)) of the narrative with the following structure:
* Given: the initial context at the beginning of the scenario, in one or more clauses;
* When: the event that triggers the scenario;
* Then: the expected outcome, in one or more clauses.

# Principles of BDD
Test-driven development is a software-development methodology which essentially states that for each unit of software, a software developer must:

* define a test set for the unit first;
* make the tests fail;
* then implement the unit;
* finally verify that the implementation of the unit makes the tests succeed.

This definition is rather non-specific in that it allows tests in terms of high-level software requirements, low-level technical details or anything in between. One way of looking at BDD therefore, is that it is a continued development of TDD which makes more specific choices than TDD.

Behavior-driven development specifies that tests of any unit of software should be specified in terms of the desired behavior of the unit.

Borrowing from agile software development the "desired behavior" in this case consists of the requirements set by the business — that is, the desired behavior that has business value for whatever entity commissioned the software unit under construction.

Within BDD practice, this is referred to as BDD being an "outside-in" activity.