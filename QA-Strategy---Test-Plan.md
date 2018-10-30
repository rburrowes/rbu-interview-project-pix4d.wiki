# Drone Flight Planner QA
31st October 2018

## OVERVIEW
This test plan will detail how quality can be maintained throughout the life of the project to develop, deploy & deliver the Drone Flight Planner web application. This web application is planned to serve an existing set of customers but in this constantly changing business environment, the ability to respond quickly is very important.

## GOALS
Detail at a high level the steps needed to implement quality in:
1. Continuous deployment
1. Continuous integration
1. Feature code delivery
1. Requirements analysis
1. Project planning
1. Definition of Done
1. Issue (Bug Tracking) management
1. Test Case Example

## DEFINITIONS
The software quality methodologies and approaches considered here are:
* Behaviour Driven Development
* Agility Software Engineering
* Test Driven Development
* Test Early Approach
* Shift-Left Testing
* Continuous improvement

### TDD/BDD Enables Shift-Left Testing
The product owner specifies the exact functionality they believe the users want from the application.
The developers ask questions based on their understanding of the system refining the description, while also recording addition behaviours needed from a development perspective.
The tester listens to both the product owner and developers, asking questions regarding various behavioral scenarios. The focus being “What if …?”

### Agility allows continuous deployment
A lightweight software engineering framework that promotes iterative development throughout the life-cycle of the project, close development to business collaboration, constant communication, tightly-knit teams and an ever release ready product. Also known as agile development. 
Automation and environment orchestration are very important aspects to getting a high level of agility for cloud-based solutions.

### Continuous improvement with total involvement
Initiatives which promote retrospective feedback and actions to solve sore points for the team developing the product makes for happy workers. Also while success is celebrated within the team a sense of achievement and understanding is shared.
The human aspect of quality software development from the perspective of the team is often overlooked. Using various techniques all team members introvert or extrovert can contribute to the success.

## QUALITY MILESTONES

### Project Planning
Predictable time to market for project deliverables. Utilize user story and development task grooming to estimate the complexity of these project issues. Based on a consistent technical team with an estimation history, thereby supplying reliable forecasts, predictions from client requirements to the fine implementations details. 
Estimates on the initial client requirements will supply the largest cone of uncertainty for the initial forecast, and accuracy will increase with the refining of stories & the tasks to complete them.
More estimation value options are allowed for the earliest planning. Different people will have different ideas but not always easy to express or communicate. The estimation agreements could require some kind of average for all to agree. For very specific tasks the estimates should be limited to ‘Big’, ‘Medium’ or Small’ values, mainly based on the opinion of the task specialist. 

### Requirements Analysis
From the time the initial client requirements are discussed for breakdown to the user stories needed to deliver the product, the team will define the behaviors required for each story & the priority concerning the risk to the project. 
Feature Code Delivery
As the story and task definitions have been completed the work to needed to have deployment environments, software release delivery, plan the component integrations, dependency management, the first delivery of feature source code & importantly for each one, implementation to assure the quality of all these must commence. 
Each feature delivered to the appropriate feature branch must be unit & unit integration tested according to the expected behavior as far effeciently possible. Build failures on the feature branch will prevent the feature to be integrated with the merged code base.

### Continuous Integration
Every feature branch build success will be subject to a pull request into the merging branch. At this point, peer reviews, code coverage & code quality should be analyzed. Some checks here are better than none. 
Unit tests considered inefficient for checking the feature will be run on the merged or integrated code. A build success here allows the independent automation tests to be executed within the environment replicating the final deployment environment. 
A successful report for the independent automation tests will update the build status for the integration branch giving the green light for a release candidate integration. The RC branch is available for validation by the product owner, early validation by the client. The independent automation tests are sourced from the master of the testers source code.

### Continuous Deployment
To make the release candidate available to the product owner and/or client to validate the latest version must be continuously deployed to the environment they can access. Monitoring, tests of successful deployment and tests of the application in the environment(s) must be in place, running & passing before any new code is deployed. Therefore accurate detection & reasoning of any issues can be made.
The master branch of the product is reserved for deployments to the clients live environment. When new code is delivered on the master branch it is continuously deployed.
The latest code in the RC branch is identical at the release time, and out of sync as new RC code is proposed. The exception is the version number. This will always differ. When new code is delivered on the RC branch it is continuously deployed.

### Definition of Done
This project team covers product, development implementation and independent testing to produce the product, therefore ‘DONE’ is defined as:
“Developer tested, independently tested, product owner defined, the team agreed behavior of the product”
“Developer tests reviewed accepted and passing.”
“Independent tests reviewed, accepted and passing.”
“Product owner accepted the validation of the delivered release candidate”
“Delivered code in RC branch available to the product owner as a web application”

## QUALITY ASSURANCE TOOLS

### Product Management & Requirements Analysis
https://www.targetprocess.com/ - Enabling collaboration on specification & visibility throughout all stages of the project. Its integrations with specialist development tools & flexibility in visually displaying all the information will satisfy every need.

### Requirements Analysis
* Backlog grooming
* Planning Poker
* Planning meetings
* Daily Meetings

### Feature Code Delivery
Javascript unit test framework

### Continuous Integration
Protractor testing tool
Jasmine test framework

### Continuous Deployment
Protractor testing framework

### Definition of Done
Target process ticket shared by all projects with associated ticket(s) for project specific criteria. The ticket and project specifics are processed through the project’s workflow. 

### Issue (Bug Tracking) Management
https://www.targetprocess.com/
Bugs are raised on RC deployments.
Defects are raised if the developer has not fixed in 2 days.
Defects are coded to pass in the tests if raised in the issue management tools. New issues are easily tracked if the test status changes from all passed.
