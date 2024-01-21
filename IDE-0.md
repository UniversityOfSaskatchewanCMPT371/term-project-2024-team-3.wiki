# Team 3: Beap Engine

## Team Members: 

* Team Leader: Ardalan Askarian
* Risk Manager: Daniel Benesh
* Build Master:Ralph Gregorio
* Dev Team Lead: Glenn Tanjoh Jong
* Q/A Team Lead: Juan Arguello Escalante
* Dev Team Members: Eric Buell, Cameron Beattie, Daniel Benesh
* Q/A Team Members: Jozua Villegas, Kamal Zrein, Marcus Kruger

## Description of Chosen Project:

For this project, the team has elected to move forward with the Built Environment and Active Populations (BEAP) Engine. BEAPEngine is a tool developed by Dr. Daniel Fuller and his team to address the needs of health research professionals for an efficient and scalable smartwatch data extraction and analysis. 

The project will revolve around upgrading the engine's client-side web-based interface to provide the users with a more seamless experience. Improvements will also target the speed and efficiency of the web app. 

## Software Architecture:

## Process Components: 

Specific step, phase, or activity within the software development life cycle. For example, it may contain requirements analysis, design, implementation, testing, and deployment, each representing a distinct phase in the development process.

## Issue Tracking: 

For issue tracking the team has chosen to use Github issues as an industry standard well-established tool. 

## Wiki Pages: 

The wiki page has been designed with a home page with navigation to other portions of the wiki. 
Other wiki pages are representative of the wikis for the different incremental deliverables. 

## Continuous Integration:

Every pull request will be checked by CI pipeline against all existing tests in repository ensuring seamless integration
Hosted on Github Actions, our CI pipeline will run for every push to master or on pull requests.
* Workfow for the pipeline:
Setup NodeJS and React -> Build both NodeJS and react -> Run all Unit and Integration Tests -> Run all E2E tests -> Automatic deploy to Digital Ocean
 
## Smoke Testing: 

## Status Reporting Mechanisms:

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

