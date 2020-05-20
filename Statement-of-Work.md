## Abstract
The following document exists to outline the Semi-Automated Satellite Tracking project. It includes the scope of work, major milestones and a definition of done.

## This Project’s Aim
### Background
Currently our client, Clearbox Systems, foresees an increase in space situational awareness within the next decade. As it is expected that the amount of satellites launched will expand year over year, a cost effective method needs to be investigated for actively tracking satellites using directional antennas for the analysis of spectrum data.

### Aim
The project aims to develop a system for tracking a satellite based on input from a user. 
The system will:
* Let users input the required satellite and then receive data for spectrum analysis
* Allow for offline storage of data to assist with future tracking
* Be closed and used by Clearbox Systems exclusively.

## Scope of Work
The MVP will include:
* A local web application, hosted on system, that will accept input of a specific satellite’s details
* A hardware component for finding and tracking the input given from the web application
* Parsing of GPS data for system location calibration and timing
* Database/Log of previously entered parameters
* An “Update on connect” feature that refreshes TLE data when connected to the internet
* An estimation of future passes using current TLE data if the system is deployed
Further work may include:
* An “Auto” mode which tracks a set of known satellites from a list of priorities
* A configuration utility, contained within the web interface, to change motor characteristics (to ease changeovers between differing motor setups and gearing changes)



## Milestones
Week | Goal
---|---
Week 4|Clarify Hardware Requirements
Week 12|MVP completed

Due to shipping delays in relation to COVID-19, the MVP deadline has been extended to Week 12 to reflect this.

## Timeline
Our team will perform weekly sprint-like segments of work so as to allow for a variance in work rate. Our progress will be tracked and discussed each week in our weekly team meeting as well as our weekly client meeting. 

## Definition of Done
As the project is an amalgamation of tasks, “Done” will be declared when the scope of work is completed to the best of the team’s ability. Upon completion of the project we will have a system of software that can locate known satellites that are within view and actively move hardware to point and track said satellites.