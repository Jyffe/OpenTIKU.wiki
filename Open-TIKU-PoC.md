# Open TIKU PoC

Purpose and motivation of the Proof-of-Concept (PoC) is to try and find out suitable architecture and OSS software stack for the Open Situational Awareness system.

The Open TIKU PoC has the following functional and non-functional requirements.

## Functional requirements (FR's)

|#|Requirement|Description|Priority|
|-|-|-|-|
|FR001|Receiving events from an external system|The system must be able to receive events from an external systems by publishing a generic Event API.|MANDATORY|
|FR002|Persistent events|The system must be able to persist the events it receives.|MANDATORY|
|FR003|Persistent targets|The system must have a persistent target (object i.e. thing that event is about) storage. For purpose of the PoC the targets can be hard coded into the system without a possibility to manage them by using the UI.|MANDATORY|
|FR004|Updating state of the targets|The system must change state of its targets automatically based on the received events.|MANDATORY|
|FR005|Persistent incidents|The system must have a persistent incident storage.|MANDATORY|
|FR006|Rule based incident creation|The system must be able to create new incidents from received events based on user defined rules.|MANDATORY|
|FR007|State history|The system must maintain a target history i.e. history if state changes.|MANDATORY|
|FR008|State machine|The system must have a user defined states and transitions for the incidents. For purpose of the PoC the states can be hard coded into the system without a possibility to managed them by using the UI.|MANDATORY|
|FR009|Incident history|The system must maintain an incident history i.e. history of state changes.|MANDATORY|
|FR010|Viewing events in a list|The UI must be able to show events in a list view.|MANDATORY|
|FR011|Viewing targets in a list|The UI must be able to show targets in a list view.|MANDATORY|
|FR012|Viewing incidents in a list|The UI must be able to show incidents in a list view.|MANDATORY|
|FR013|Viewing event details|The UI must be able to show detailed event information.|MANDATORY|
|FR014|Viewing target details|The UI must be able to show detailed target information.|MANDATORY|
|FR015|Viewing incidents details|The UI must be able to show detailed incident information.|MANDATORY|
|FR016|Changing state of incident|The UI must allow changing state of an incident based on the defined state transitions.|MANDATORY|

## Non-functional requirements (NFR's)
|#|Requirement|Description|Priority|
|-|-|-|-|
|NFR001|Web UI|The system must provide a Web UI for viewing the information.|MANDATORY|
|NFR002|OSS|The system must be based purely on OSS.|MANDATORY|
|NFR003|Scalability|The system must scale from a single node to a large scale cloud environment.|MANDATORY|
|NFR004|HA|The system must be highly available without a single point of failure.|MANDATORY|
|NFR005|Responsive UI|The UI must be responsive and work with any touch points.|MANDATORY|
|NFR006|Real-time information|The UI must be able to show real-time information about any changes in events, incidents and targets.|MANDATORY|

## Use cases

|ATTRIBUTE|VALUE|
|-|-|
|ID|UC01|
|Use Case|Change in external system state|
|Related Requirements|FR001, FR002, FR010, FR013|
|Primary Actor|TIKU Operator|
|Epic / User Story|In order to maintain situational awareness as a TIKU Operator, I want to see any state changes happening in the observed domain.|
|Stakeholders|None|
|Preconditions|1. Open TIKU is up and running<br/>2. There is at least one external system integration up and running|
|Postconditions|Minimal guarantees:<br/>Success guarantees:<br/>1. Change in the external system state is visible in Open TIKU UI|
|Triggers|An external system sends an event to Open TIKU about its state change.|
|Basic Flow|1. An external system sends an event to Open TIKU about its state change by using the Generic Event API published by Open TIKU.<br/>2. Open TIKU stores the event in a persistent storage.<br/>3. Open TIKU notifies the Web UI about the new event.<br/>4. Web UI shows the event in the UI.<br/>5. The TIKU Operator sees the new event in the UI and is able to view the event details.|
|Extensions|None|
|Error Scenarios|TBD|

|ATTRIBUTE|VALUE|
|-|-|
|ID||
|Use Case||
|Primary Actor||
|Brief||
|Stakeholders||
|Preconditions||
|Postconditions||
|Triggers||
|Basic Flow||
|Extensions||
|Error Scenarios||


## User stories

## Architecture

## Technology stack

## Tool chain
### Modelling
Visual Paradigm CE https://www.visual-paradigm.com/