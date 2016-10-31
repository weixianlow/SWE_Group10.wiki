# Sprint 1

## Group Meetings
1. Date: 10/27/2016: 2:00-3:15pm
Location: W0013 Lafferre
Attendance: All

2. Date: 10/30/2016: 7:00-9:00pm
   Location: W2003 Lafferre
   Attendance: All

## Overview of Sprint Requirements:
The main goals of this weeks sprint are as follows:

1. General

* Sprint documentation - Everyone
* Complete Setup of Deployment Environment - Wei Xian
* Organize GitHub Repo - Wei Xian

2. Database

* Finalize ERD - Andy
* Database Creation SQL - Andy
* Implement DB, seed data for development Dewi, Wei Xian

3. User Interface

* Complete design of the user interface (all screens) - Alex
* Complete design of the information architecture - Alex

4. Testing and Documentation

* Build tests for data insertion, updating, and deletion - Kate, Assia
* Regression Testing - Kate, Assia

# Additional Documentation for Individual Tasks

## Database - Andy Hine

The first step in this sprint was to finalize the system ERD. We will be using a MongoDB no-SQL database to implement this system, but a complete ERD helps everyone understand the complex relationships that are going on within the manifests and between the users. I completed this ERD and added it to our complete documentation. Along with the ERD, I created a mock SQL database to further visualize content and variety of our data. These documents were pushed into the repository on 10/30.


## Deployment - Wei Xian Low

The deployment of this web apps is created and deployed on Amazon Web Services (AWS) running on Ubuntu 14.04. A LAMP (Linux, Apache2, mySQL (Replaced with mongoDB), pHp) stack is installed on the server with mondoDB being used instead of mySQL. 

Apache is then configured with the proper SSL certificate, forcing all connection to the server to be under HTTPS, ensuring a secure connection is maintained. The SSL certificate is then automatically renewed everyday using a cron job, to ensure the SSL is the latest.

The URL to connect to the database is https://cs4320.weixianlow.me, there is also a testing subdomain (https://test.cs4320.weixianlow.me) to provide developers a place to test out the system without affecting the main working program. 

A 'Hello World' page is then generated on the server and it's currently available on the URL. 

Process connecting to server:

1. Obtain .pem file from Instance Owner
2. Convert .pem to .ppk file (depending on application you would use)
3. Every connection to the server either through SSH/Putty or FileZilla will require the .ppk for authentication (No password will be needed). 
4. Connect to server with user account ubuntu.






