OCDX Research Project

Version 1

17 October, 2016

Group 10:

Kate Watkins

Andy Hine

Dewi Kharismawati

Alex Wilhelm

Assia Hardiman

Wei Xian Low

GitHub: [https://github.com/Ahine/SWE_Group10](https://github.com/Ahine/SWE_Group10)

Drive:[https://drive.google.com/file/d/0Bzc5cB9bdfSUdXJXa3NvNEFBSDA/view?usp=sharing](https://drive.google.com/file/d/0Bzc5cB9bdfSUdXJXa3NvNEFBSDA/view?usp=sharing)

## Table of Contents

- Requirements Analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2 
    - User Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2 
    - System Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . 2 
    - Use Cases . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3 

- System Design . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .11 
    - Screen Views . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .11 
    - Class List . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14 
    - Table List . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14 

- Change Log. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        20 
- Glossary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        21 

## 

## Requirements Analysis

Expected Users

We begin by identifying four expected users for this system:

- Students - Read only, not affiliated with the research 
- Researchers - Collecting data 
- Data Scientists - Analyzing data/make predictions 
- System Admins - Maintain the system 

### User Requirements

A typical user expects the following from this system:

- To be able to browse through a collection of research data that was compiled and formatted as per the OCDX specification. 
- As a researcher, to be able to upload their own collections of data formatted as per the OCDX specification. 
- As a researcher or a student, to be able to download collections of data to their local machines in order to further their own research, or for educational value. 
- A Student should be able to view the data in a visually appealing format. 
- Researches should be able modify data sets. 
- Researchers and Data Scientists can make edits to manifests 

### System Requirements

- Database: 
    - For this project there is a need for a database in which we will use MySQL or SQL 
    - Database security is a must, through hash functions and encryption we will protect the data that is uploaded to our system. 

- Servers: 
    - This product will need to have servers for hosting, and possibly in multiple locations. 
    - Backup servers to account for potential failure. Losing all of this data and cross-research could be detrimental. 

- Web Service: 
    - In this project a web service will be needed, and for this we will use Microsoft Azure, or Amazon Web Service.  

- Internet Connection: 
    - For a user to use this product, they will need to be connected to the internet (wireless or ethernet). 

- Deployment: 
    - For building and deployment we will use Microsoft Azure or Amazon Web Service. 

- Operating Systems: 
    -  We we deploy for MAC OS, and Windows. Maybe be able to go mobile? 

### Use Cases

For each of the use cases detailed below, one or more of the expected users will take part in an activity relative to the OCDX process.

Browse Manifest

When the user searches by keyword, relevant manifests and corresponding SNC files are displayed with brief descriptions on what the data and files hold. This use case will activate whenever a user chooses to search or browse the manifest available in the website.

Functional Requirements and Non-Functional Constraints

- "Date Uploaded" will be differentiating factors for multiple sets of SNC files for the same data set. 
- A search entry provided by the user if the user decides to search for a manifest. 
- A search on Manifest returns a collection of appropriate results, in user’s choice of list or table view. 
- Search results can be filtered or sorted alphabetically or by length, keyword etc. 

Non-Functional Constraints

- Minimum of one manifest available for browsing. 
- Search by Manifest returns a maximum of ten results per page. 

Technical Requirements

- Providing user a list of manifest available. 

Primary Actors

- Researchers 
- Students 
- Data Scientists 
- System Admins 

Pre Conditions

- User has provided a search entry or clicked the button to show and browse all manifest. 

Main Success Scenario

- A list of manifest is listed on the website for the user and the corresponding datasets and manifest pertaining to the manifest shown.