# Team 3: Beap Engine
# Presentation Slides  
https://docs.google.com/presentation/d/16HkNyF2TPJI5lBkLvq_U3FUixSLkHY-M2O1Ebjfsulc/edit?usp=sharing 

 
[ID0 Presentation Team3.pdf](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-3/files/14031091/ID0.Presentation.Team3.pdf)


## Team Members: 

* Team Leader: Ardalan Askarian
* Risk Manager: Daniel Benesh
* Build Master:Ralph Gregorio
* Dev Team Lead: Glenn Tanjoh Jong
* Q/A Team Lead: Juan Arguello Escalante
* Dev Team Members: Eric Buell, Cameron Beattie, Daniel Benesh
* Q/A Team Members: Jozua Villegas, Kamal Zrein, Marcus Kruger

## Description of Chosen Project:

For this project, team 3 has elected to move forward with the Built Environment and Active Populations (BEAP) Engine. 

BEAPEngine is a tool developed by Dr. Daniel Fuller and his team to address the needs of health research professionals for efficient and scalable smartwatch data extraction and analysis. The web app hosting the engine's UI will allow users to upload their raw data downloaded from the respective smartwatch servers depending on the smartwatch model. The engine's different backend components then work toward parsing and analyzing to generate processed and predicted data that is saved to the database and accessible for user download. (Figure 1)

The team's role revolves around remodelling the engine's client-side web-based interface to provide users with a more seamless experience. Improvements will also target the speed and efficiency of the web app through the use of machine learning algorithms and/or improvements to the data handling processes.

![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-3/assets/102385296/7e93c9bd-c728-407c-a02a-73800491593c)

Figure 1 is taken from Dr. Fuller's BEAPEngine description document


## Software Architecture:

We will follow a client-server combined with a layer architecture picking up from what was already provided to us. The website's UI will be the client part of the application while the server will be in charge of processing all the data and handling the ML algorithms used for prediction. 

![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-3/assets/60185117/fcee0f49-cf8d-4904-bcc4-af8c3ea1159f)

Figure 2 is taken from Dr. Fuller's BEAPEngine description document


## Process Components: 

Specific step, phase, or activity within the software development life cycle. For example, it may contain requirements analysis, design, implementation, testing, and deployment, each representing a distinct phase in the development process.

## Issue Tracking: 

We are using GitHub issue because it is a centralized hub for managing and tracking tasks, bugs, or feature requests within a software project. Leveraging Markdown, helps us to format and stylize issue descriptions, comments, and documentation, enhancing readability. Labels help us to categorize and prioritize issues, providing quick insights into their nature or urgency.

Milestones allow us to handle group-related issues, aiding project organization and setting specific goals for development phases. This ensures a structured approach to issue resolution. Assigning tickets to team members is crucial for task delegation, fostering collaboration, and holding individuals accountable for specific responsibilities.

For our issue template, we are going to use the following template: "Issue #-Title," which helps to keep track of our issues with a number that streamlines the creation process by providing a predefined structure for issue details. This consistency improves communication and understanding among team members.

## Wiki Pages and Notion: 

The wiki page has been designed with a home page with navigation to other portions of the wiki. 
Other wiki pages are representative of the wikis for the different incremental deliverables. Also, we are using notions to keep track of draft of our notes and anything that is not code. 

## Continuous Integration:

Every pull request will be checked by CI pipeline against all existing tests in repository ensuring seamless integration
Hosted on Github Actions, our CI pipeline will run for every push to master/development/release or on pull requests.
* Workfow for the pipeline:
Setup Java and React -> Build both Java and react -> Run all Unit and Integration Tests -> Run all E2E tests -> Automatic deploy to Digital Ocean
 
## Smoke Testing: 

* Our initial smoke testing, will consists of using Fitbit and Apple Watch data and upload it to the the server. We will try processing the data and download it as a .csv file. We will also test that the different predicting algorithms generate files (not test to the algorithm themselves). 

## Status Reporting Mechanisms:
Github marketplace has actions that allows us to create and publish test results in Github (https://github.com/marketplace/actions/test-reporting) and summary code coverage of tests in Jest (https://github.com/marketplace/actions/jest-coverage-report) to ensure software is in a useful state to be shared.

## Version Control Structures:  
Gitflow Structure:  
* Main Release Branch
* Development Branch
* Individual Feature Branches
* Possibility of Hotfix Branches

This structure is beneficial to our project because it allows for an additional check for problems to be found before they are merged into the main production branch. This is especially beneficial due to our team being composed of only junior developers.

## Tools used: 

* Final Deployment: Docker
* UI testing: Jest  
* End-to-End Testing: Playwright  
* UI mock: Figma and Canva 
* Static code analysis and Code styling: Eslint and Prettier.js
* Logging: Rollbar

