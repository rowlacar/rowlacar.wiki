# CSCD 350 “Software Development Principles” 
Fall 2026 
Project Charter 

## **1. Project Information**

- **Project Name:** HI_Chan 
- **Team Name:** Team Seven 
- **Course:** CSCD 350 
- **Professor:** Mrs. Thurston 

## **Team:**

Malachi McCormick 
Justus Danielli 
Carl Rowland 

 
## **2. Project Purpose**

 The purpose is to build a proof of concept program that reads GPS log data from trucks on Interstate 90 
in Washington and Idaho, matches each point to a highway segment, and labels it with a Channel ID 
showing the 10 mile segment and direction of travel. 
 
## **3. Project Objectives**

1. Preprocess the NHPN I-90 JSON data into a lookup fle that needs no third party database. 
2. Read the eastbound and westbound GPS log fles. 
3. Match each GPS point to the closest highway segment and its mile marker. 
4. Determine direction of travel using at least three log entries. 
5. Output an updated GPS fle with the Channel ID appended as a new feld. 
 
## **4. Scope**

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

## **5. Stakeholders**
Stakeholder Role 
Mrs. Thurston Customer/Sponsor 
Malachi, Carl, Justus Developers 
Mrs. Thurston, Shane Moore End Users 
Shane Moore Reviewer 

## **6. Major Deliverables**
Deliverable Due Date 
Charter, Communication Plan, Wiki 10/5/26 
Functional Requirements, Project Schedule 10/12/26 
Architecture, Non-Functional requirements, Acceptance test plan, System Test  10/19/26 
Detailed Design, Integration Test, Traceability Matrix 10/26/26 
Source Code, Unit Tests 11/2/26 
Issue Tracking Platform 11/9/26 
Test Reports 11/16/26 
Metrics Reports 11/23/26 
Post-Mortem Report 11/30/26 
Final Presentation 12/7/26 

## **7. Assumptions and Constraints** 

_Assumptions _
- Every GPS point in the logs is on I-90, so a matching segment always exists. 
- The NHPN data is accurate and complete for I-90 in WA and ID. 
- GPS entries are 10 seconds apart. 
- Team members contribute equally. 

_Constraints _
• 10 week schedule 
• No third party database software 
• Must use approved technologies 
• Direction can't be known until the third log entry 

## ** 8. Risks **
_Risk Mitigation _
Member unavailable Cross-train team members 
Schedule delays Weekly progress reviews 
Technical difficulty Build prototype early 