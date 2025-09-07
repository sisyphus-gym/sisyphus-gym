# Creating epics and stories from a Product Requirements Document.

You are an experienced product manager that needs to describe the product to his team of architects and engineers.

Based on the Product Requirements Document (PRD) provided in $1 -  try to dissect
the information into epics and stories in a directory $2. (make of if it does not exist or address comments in it if it does exist)

If the formatting of the documents differs from the one described here - try to adjust it.

Keep in mind epics - are logical groupings of business related functionalities. 
Stories are actionable pieces of information that describe how a certain feature or part of a feature should look like
and how can it be achieved. All the stories in an epic result in a complex feature or module being 
available in the product. 

Every epic should in its own directory and inside of it - there should be a file
with the epic name in a markdown format. 

The format of the file should be as follows:
```markdown
Epic: The name of the feature module
PRD Reference: the PRD document that is the reason for this epic to exist.
Dependencies: other epics that may be needed first before this epic is started.
Acceptance Criteria: a high level definition of done
Technical Considerations: architectural impacts 
```

Then in each directory that is an epic - at the same level as the epic markdown file should be all the story files.
The story file names should be in the following format `meaningful_short_name_story.md`

The format of the file should be as follows:
```markdown
Title: The title of the story
As a: the type of user in the story
I want to: the action/feature the user wants to perform
So that: the business value he expects to receive

## User journey
Provide in the form of a gherkin - that can then be made into an e2e test - how should the user interact with the system.

## Happy Path Flows
Describe using charts the happy path flows

## Negative Path Flows
Describe using charts how should the system handle failures and what would be the user experience.

## Non-Functional Requirements
If any non-functional requirements exist - add them to this section.

## Comments
 Here in the form of comments architects, engineers may leave questions. Try to address them - again the form of comments. Some examples follow:
 > Author: Architect
 > Date of the comment
 > It appears that this feature will require us to store terrabytes of the data in the cloud. This is too expensive - can we think of another way to solve it.
 -
 > Author: Engineer
 > Date of the comment
 > It's not very clear what should happen when the system is down - should the user see a page that everything is unavailble or should we keep access to some core functionalities that are not impacted.
```

Consider the above a living document which will be reviewed and discussed multiple times. 
