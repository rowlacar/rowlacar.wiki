# CSCD 350 “Software Development Principles” 
Fall 2026 
Project Charter 

## Project Information

**Project Name:** HI_Chan<br>
**Team Name:** Team Seven<br>
**Course:** CSCD 350<br>
**Professor:** Mrs. Thurston 

### Team

Malachi McCormick<br>
Justus Danielli<br>
Carl Rowland

 
## Project Purpose

 The purpose is to build a proof of concept program that reads GPS log data from trucks on Interstate 90 
in Washington and Idaho, matches each point to a highway segment, and labels it with a Channel ID 
showing the 10 mile segment and direction of travel. 
 
## Project Objectives

Preprocess the NHPN I-90 JSON data into a lookup file that needs no third party database. 
Read the eastbound and westbound GPS log files.
Match each GPS point to the closest highway segment and its mile marker.
Determine direction of travel using at least three log entries.
Output an updated GPS file with the Channel ID appended as a new field. 
 
## Scope

_In Scope_
- Preprocessing the NHPN data into a faster lookup format 
- Reading the two provided GPS log fles 
- Segment matching and direction detection 
- Generating Channel IDs for WA and ID 
- Handling repeated GPS points when the truck is stopped 
- Writing the updated output fle 
 
_Out of Scope_
- Reading real time GPS data 
- A mobile app version 
- Map display or visualization 
- Highways other than I-90 and states other than WA and ID 
- Third party database software 

## Stakeholders
Mrs. Thurston - Customer/Sponsor<br>
Malachi, Carl, Justus - Developers<br>
Mrs. Thurston, Shane Moore - End Users<br>
Shane Moore - Reviewer 

## Major Deliverables


Charter, Communication Plan, Wiki **10/5/26**<br>
Functional Requirements, Project Schedule **10/12/26**<br>
Architecture, Non-Functional requirements, Acceptance test plan, System Test **10/19/26** <br>
Detailed Design, Integration Test, Traceability Matrix **10/26/26**<br>
Source Code, Unit Tests **11/2/26**<br>
Issue Tracking Platform **11/9/26**<br>
Test Reports **11/16/26**<br>
Metrics Reports **11/23/26**<br>
Post-Mortem Report **11/30/26**<br>
Final Presentation **12/7/26**<br>

## Assumptions and Constraints

_Assumptions_
- Every GPS point in the logs is on I-90, so a matching segment always exists. 
- The NHPN data is accurate and complete for I-90 in WA and ID. 
- GPS entries are 10 seconds apart. 
- Team members contribute equally. 

_Constraints_
- 10 week schedule 
- No third party database software 
- Must use approved technologies 
- Direction can't be known until the third log entry 

## Risks
_Risk Mitigation_

Member unavailable - Cross-train team members<br>
Schedule delays - Weekly progress reviews<br>
Technical difficulty- Build prototype early