
# SDS - Software Design Specification

***
## Introduction Document Goals
The Modi'in Illit municipality has a department that handles ongoing maintenance of databases on various events in the city.
Today, all events in the city are managed by hubs that enter all the information into the Excel tables, creating information overlaps that arise from typing mistakes and other human errors, and to messy, unmanageable information.
We want to create a system that will make it easier for the coordinators to do their work and make it easier for the department manager to track the information in the most convenient and efficient manner.
***
## Main Product Features & Capabilities
![](http://www.up2me.co.il/images/98979020.jpg)

***

## Risk Management
| Sort by priority  | Description of risk | Owner | Possible Impact | (%) Prob  | Impact (L,M,H,VH) | Risk Code  | Mitigation Plan / Contingency Plan |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
| 1  | The team members are getting trouble with the framework  | All Programmers  | delays the project and will lead to poor quality product   | 90% | VH | ![#ff0000](https://placehold.it/150/ff0000?text=+)| All the developers will learn the framework before they start to program  |
| 2  | There is no direct contact with the help desk of the municipality  | PO (Hadar Dabah)  | delays the project and can cause to assumptions that may be wrong  | 80% | VH | ![ff0000](https://placehold.it/150/ff0000?text=+) | Before start programming we will try to get all the information we need about technical issues  |
| 3  | Lack  of availability of programmers (other jobs, studies)  | All Programmers  | Can cause delays and pressure among developers  | 70% | H |    ![#ff6600](https://placehold.it/150/ff6600?text=+)  | we will use a Kanban board  |
| 4  | The client have lots of requirements  | All Programmers  | Focus on less important issues and cause pressure among developers  | 60% | H |  ![#ff6600](https://placehold.it/150/ff6600?text=+)  | Start dealing with the main task and then prioritize the other tasks  |
| 5  | Unclear requirements  | PO (Hadar Dabah)  | Can cause client dissatisfaction  | 30% | H |  ![#FFD700(https://placehold.it/150/#FFD700?text=+) | keep in continuous touch with the customer  |