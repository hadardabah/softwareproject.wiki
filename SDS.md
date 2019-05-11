
# SDS - Software Design Specification

***
## Introduction
This document will describe the software architecture and design of 'Modi'in Illit' project, an events management software. The main goal of this document is to bring us into deeply understanding of the software we are going to program.
This document will facilitate the organization of the project, the division of work between the group members and the transfer of ideas that stands behind the project.

## use cases
| Use case  | Description | 
| ------------- | ------------- | 
| login  | Manager and Coordinator have to enter email and password to get into the website  | 
| Add more fields  | Only the manager have the option to add fields to drop down lists  | 
| Manage budgets  | Only the manager have the option to enter to the budgets screen and add there details  | 
| Enter a catalog event  | Describes the option to fill out an event details and add it to the repository  |
| Human Resource Management  | Describes the option to fill out an employee details and add it to the repository  |
| Manage reports  | Describes the option to track the schedule of events, buildings, personnel, budget and suppliers  |
| Monitoring infrastructure data  | Describes the option to track the equipment needed for each event  |
***
## Architecture Diagram
![](http://www.up2me.co.il/images/49964082.jpg)
***
## Class Diagram
![](http://www.up2me.co.il/images/43058068.jpg)
***
## Persistence

### Saving Data
This section covers up the way we'll write data to Firebase Realtime Database.
1. Write and replace data to a defined path.
2. Update some of the keys for a defined path without replacing all of the data

We starting by saving  the user data of the coordinator and the manager of Modi'in Illit events department. We'll store each user by a unique username. Since each user will have a unique username We'll  create a database reference to our user data (login in the class diagram).   

We will also keep the entire reporting department (for example: finance provider, amount and amount status - i.e. we are in overdraft etc.) (budget in the class diagram).
All details from the catalog shows can be changed, so we have an option for updating saved data to write multiple children of a database location at the same time without overwriting other child nodes.
***
## Risk Management
| Sort by priority  | Description of risk | Owner | Possible Impact | (%) Prob  | Impact (L,M,H,VH) | Risk Code  | Mitigation Plan / Contingency Plan |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
| 1  | The team members are getting trouble with the framework  | All Programmers  | delays the project and will lead to poor quality product   | 90% | VH | ![#ff0000](https://placehold.it/150/ff0000?text=+)| All the developers will learn the framework before they start to program  |
| 2  | There is no direct contact with the help desk of the municipality  | PO (Hadar Dabah)  | delays the project and can cause to assumptions that may be wrong  | 80% | VH | ![ff0000](https://placehold.it/150/ff0000?text=+) | Before start programming we will try to get all the information we need about technical issues  |
| 3  | Lack  of availability of programmers (other jobs, studies)  | All Programmers  | Can cause delays and pressure among developers  | 70% | H |    ![#ff6600](https://placehold.it/150/ff6600?text=+)  | we will use a Kanban board  |
| 4  | The client have lots of requirements  | All Programmers  | Focus on less important issues and cause pressure among developers  | 60% | H |  ![#ff6600](https://placehold.it/150/ff6600?text=+)  | Start dealing with the main task and then prioritize the other tasks  |
| 5  | Unclear requirements  | PO (Hadar Dabah)  | Can cause client dissatisfaction  | 30% | H | ![FFD700](https://placehold.it/150/FFD700?text=+)| keep in continuous touch with the customer  |