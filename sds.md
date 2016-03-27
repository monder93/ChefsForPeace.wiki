# SDS - Software Design Specification

## Document Goals

This document will explain the software design and the architecture of the "Chefs For Peace" Project web application.
The document will show us the system design in several views of diagrams, for example : the communication, functionality and behavior between the various components of the system.it will summarize the risks and the non-functional requirements.

### Main Product Features

* **Sign-up & Log - in System** - The web application provides Sign-up&Log-in for chefs and members .
* **Chat System** :speech_balloon: - ability to chat using facebook comments.
* **Messages**    - ability to send mails and sms from the web application to all members .
* **Invitations** - ability to invite members to meetings and workshops.

## UML Diagrams
### Deployment Diagrams
![depolymentDiagram ](https://github.com/monder93/Files/blob/master/deploymentDiagram.jpg)

### CRC Cards & Class Diagrams

![crcDiagram](https://github.com/monder93/Files/blob/master/crcDiagram.png)

![classDiagram](https://github.com/monder93/Files/blob/master/classDiagram.jpg)

### Behavior : Sequence and/or State Diagrams

![LoginSequence](https://github.com/monder93/Files/blob/master/LoginSequence.png)

### Persistence

The data will be saved in a Mongo database structure:

* **Members** - information about the members will be saved in the database .

* **Languages** - languages display will be saved in the database in order to show the web application in different languages.  

### Non-functional Requirements

* The saved languages interfaces in the database will provide easy way to change the web application languages display in order to make it easy for every application user.  

### Initial Test Plan

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]