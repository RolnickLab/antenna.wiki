# Project Tracking
Work is currently tracked in the following Github Project : https://github.com/orgs/RolnickLab/projects/8

# Github Milestones
**[Github Milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones)**
in this project are used like [epics](https://www.atlassian.com/agile/project-management/epics) 
and [user-stories](https://www.atlassian.com/agile/project-management/user-stories) are used in Jira.

They represent groups of related issues that aim to solve a specific problem in a given time frame.

A **Milestone** in this project can be use to represent the following:
* Related group of issues around a specific theme/problem
  * _Improve performance of database queries_
* A parent task for issues that implement a larger functionality or body of work
  * _Implement auto-deploy mechanism of new models_
* An end goal from a user perspective
  * _Allow users to add datasets via new self-service module_

All **Milestones** should have due dates. **Milestones** and their issues should always be part of ongoing or committed work efforts.

If you just want to group issues together or classify them, please consider using **Labels** instead.

# Sprints
We use sprints in this project simply to structure the work in a digestible way.

We strive for sprints that are achievable; it's better to complete a sprint and get a head start on the next one, 
than constantly dragging issues from sprint to sprint.

That being said, sprints are built on estimates, and estimates are not easy to get right.

### The life of a ticket:

* All Issues begin in the [Issues list](https://github.com/RolnickLab/antenna/issues)
* Add Backlog status if we want to address the ticket (can be tagged Backlog & prioritized at any time)
* Schedule in a Sprint when starting a sprint or planning ahead
* Assign person who needs to define the ticket
* Add "Ready to be picked up" tag

# Working with Issues
Once an issue is created and work is ready to start, you should either create the branch using the **Create a branch** option in the *Development* field, or manually link the branch to it's issue. 

<img src="https://github.com/user-attachments/assets/c63fc961-2571-40f8-acf8-6f1796538f24" alt="drawing" width="400"/>

This is important in order to easily be able to track the work being done, especially when an issue is paused for a while and taken up by a different person later.

# Creating Issues
Issues represent a specific ideas, tasks or problems. They are the building blocks we use to keep track of what needs to be done 
in the project.

You are strongly encouraged to use the templates provided when creating new issues.

When creating a new issue:
* Fill the different sections of the issue template
* Fill the appropriate fields on the right side
  * Assign the issue as soon as possible (when possible)
  * Labels
  * Projects
  * Milestones

[Good example](https://github.com/RolnickLab/antenna/issues/671)

## Labels
[The labels field](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels) should be used 
whenever possible to help with the organisation of issues.

Labels can represent the kind of work required by an issue (_new feature_, _bug_, ect.), the platform components that are concerned (_frontend_, _backend_, _infrastructure_, etc.) or any other useful information or category (_good first issue_, _needs elaboration_, _duplicate_, etc.)

Please be mindful when creating new labels to avoid confusion or duplication with existing labels.

Labels are not limited to issues and can be used in Pull Requests and discussions too.

## Milestones
Link the issue to an appropriate Milestone, if applicable. 

If you feel the need to add an issue to multiple milestones (which can't be done in Github anyway), your issue probably needs to be redefined or you are not using milestones appropriately (please see the Milestones section above).

## Project Fields

### Status
The status of an issue should be updated accordingly. At the very least, when an issue is detailed enough, 
status should be set to _Ready to be picked up_.

### Priority
Priority is a very important field and should always be set. Priority helps the team manage and select future issues to work on and 
allows the team to have more autonomy overall.

Priority should be in relation to how urgent an issue is in the context of current project goals.

Ex:
* An issue already committed to by the team and/or vital for a partner would be High priority.
* A feature that has been requested, but not a blocker for existing workflows would be Normal priority.
* A bug that prevents a core feature of the platform from working would be of Critical priority.
* A bug that is an annoyance or affects a only tiny part of the code base would be Low priority.

### Size
This is the first level of estimation and is required for all new issues. This estimate is a ball-park estimation and helps with initial 
scoping when planning sprints and milestones.

### Estimate
This should be filled after a preliminary analysis of the task has been done. Its usefulness is to help plan at the sprint level and help with timeline projections and project tracking.

The estimate should be in person-days and should include appropriate time for the applicable steps (analysis, implementation, tests, documentation, review and deployment).

An estimate that is larger than 6 person-days indicates that an issue might be too big and probably needs to be split 
into smaller issues. The bigger the estimate, the more likely the estimate is off.

Ex. a larger task split into 3 separate tasks: 
1. a first task that is purely analysis and exploration
2. a second task that refactors existing code in preparation of the new feature
3. a final task that implements the new feature itself

Estimates are NOT commitments and should be revised when needed (and as soon as needed); they are metrics to help us on one hand budget our capacity and on the other have a better idea of what we can achieve in a given span of time. 

### Sprint

# Creating Pull Requests
