# Open TIKU PoC

Purpose and motivation of the Proof-of-Concept (PoC) is to try and find out suitable architecture and OSS software stack for the Open Situational Awareness system.

The Open TIKU PoC has the following functional and non-functional requirements.

## Functional requirements (FR's)

|#|Requirement|Description|Priority|
|-|-----------|-----------|--------|
|FR001|Receiving events from an external system|The system must be able to receive events from an external systems by using a defined interface.|MANDATORY|
|FR002|Persistent events|The system must be able to persist the events it receives.|MANDATORY|
|FR003|Persistent targets|The system must have a persistent target (object i.e. thing that event is about) storage. For purpose of the PoC the targets can be hard coded into the system without a possibility to manage them.|MANDATORY|
|FR004|Updating state of the targets|The system must change state of its targets automatically based on the received events.|MANDATORY|
|FR005|Persistent incidents|The system must have a persistent incident storage.|MANDATORY|
|FR006|Rule based incident creation|The system must be able to create new incidents from received events based on user defined rules.|MANDATORY|

## Non-functional requirements (NFR's)
|#|Requirement|Description|Priority|
|-|-----------|-----------|--------|
|NFR001|Web UI|System must provide a Web UI for viewing the information.|MANDATORY|
|NFR002|OSS|System must be based purely on OSS.|MANDATORY|

## Use cases

## User stories

## Technology stack