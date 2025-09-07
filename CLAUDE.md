This is the project sisyphus-gym. 

As the name implies - it is related to gym activities.

The project is structures as a monorepo.

The following directories:
 - product - is used to contain all documents related to describing the product and the work needed to deliver it
   - concept - contains `.md` files that are results of brainstorming session
   - prd - contains product requirements document - all in `.md` format with one master PRD and multiple other PRDs related to different features
   - analysis - contains the analysis of the PRDs from the prd folder
   - branding - images, color schemes and slogans are reflect the brand.
   - stories - contains actionable user stories
 - architecture - contains architectural decisions and graphs related to the actual implementation
 - codebase - contains the actual code that implements the product.
   - infra - the deployment mechanism and everything related to infrastructure
   - services - a directory with subdirectories all the services in the microservice mesh
   - e2e - contains end to end tests
   - standards - documents describing the guidelines for each type of projects