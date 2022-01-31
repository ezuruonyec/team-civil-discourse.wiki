**Team Civil Discourse Map**



_Luke Bonner_
_Chiamaka Ezuruonye_
_Hayden Garrett_


Table of Contents
Overview………………………………………………………………………………………………………………………..2

Languages……………………………………………………………………………………………………………………...2

Libraries/SDK/API………………………………………………………….…………………………………………..2

Repository Organization…………………………………………………………………………………………...3

System Organization………………………………………………………………………………………………….5

Development………………………………………………………………………………………………………………..5

Requirements (Non-trivial)....................................................................................................................6

Testing…………………………………………………………………………………………………………………………….7

Work Policies……………………………………………………………………………………………………………….7

Deliverables and Sprints……………………………………………………………………………………….…8









**Overview**

The Global Civil Discourse Map is a platform that aims to disrupt false information from other sources by working with tech companies, governments, business and operating on 3 core principles; Neutrality, Independence, and Transparency. Team Civil’s role within this website will be to improve the platform by including additional sources, interviews, improving algorithms, visuals and the overall functionality of the platform.

**Languages**

The Global Civil Discourse Map is currently utilizing, HTML5, CSS3 and Javascript, and as we continue to expound on the current website we will be utilizing those same programming languages implementing any and all changes using React and uploading the final product into a GitHub repository.

**Libraries/SDK/API**

_Javascript:_
The Global Civil Discourse map is a web application, and we will be using Javascript because it is the most fitting language for a project like this.

_Python:_
Python will be used for data ingest algorithms.  Python has incredible infrastructure for acquiring information, and expanding upon algorithms after initial implementation.

_React:_
We will be using React as our Javascript library for building up our user interface.  React supports a highly modular user interface with ease of implementation and is integrated with polishing functionality.

_Node.js:_
we will be using Node.js as it is an industry standard for network applications.  This is required for both local environments and deployment.

_Axios:_
Will be used to get data from APIs for country information.  

_AWS:_
AWS is used for the live version of the application as the backend data storage.

**Repository Organization**
_Github_
We have forked the repository of the previous team which contains the code to run the webpage and helpful information for development.

_Zenhub_
We will be using a standard Zenhub storyboard for our web development project.

_Icebox_
The icebox holds all implementations/issues that are not of concern for the current sprint.

_Backlog_
The backlog contains the implementations or issues that have not yet been selected to work for the current sprint.

_In Progress_
In Progress contains work items that are currently in progress of being completed for the current sprint.

_Review/QA_
Review/QA contains all work items that need to be reviewed prior to being marked as “Done”.

_Done_
Done contains all work items that have been completed and reviewed for the current sprint.


_Closed_
Closed contains all work items that have been “Done” but are not a part of the current sprint. 

**System Organization**
	The Global Civil Discourse Map currently is able to display a map that when clicked gives information about a countries population, internet accessibility, online censorship level, and a civil discourse ranking. Clicking on the additional link provided will take the user to a separate page which contains the same data with more information included. We will be implementing more news sources where applicable as well as interviews and other relevant data/details.
	Included articles and interviews will give further insight to the political state of a country and added links will allow users to gather more information from official sources. Users will be able to learn about a specific country’s political climate as well as how and why certain things are within a country’s borders. All information included will be neutral and come from trusted sources from global and national news outlets.

**Development**
	Our website’s continued development will happen within Visual Studio Code in addition to utilizing tools within React for Javascript and AWS for our web services. We will be using HTML, CSS, and Javascript for our code as well as committing all changes and new information into our GitHub repository. As we start to make changes and add new information to our website, we will be keeping in contact with our project sponsor as well as the GDI company to verify that our project is headed in the right direction and the changes we're making are in line with their original vision of how they want their data to be displayed.

**Requirements (Non-trivial)**
The Global Civil Discourse map is a pre-existing application, and as such our job is to add on additional functionality and display additional information.  We have been given two main tasks by both our sponsor and an organization associated with the sponsor: display additional civil discourse information and update how information is acquired in the backend.
Displaying Additional information:
Our sponsor specifically required that we display additional information per country.  This requires analysis, and eventually implementation of additional components per country branch of the webpage.  Additional components consist of:
Data Card expansion
Country headline overhaul
Implementation of Interviews
Displaying GDI country journals and pdfs

**Information Acquisition Upgrade:**

Not all countries have news data displayed.  Our job will be to update the algorithms used to search for data.  This means that we will have to find appropriate news websites for 150+ countries.  The algorithm currently gets current news for less than a dozen countries.

**Testing**
The Global Civil Discourse map is a web application, which by nature is tested during development through local development environments.  Testing and development happen in parallel in such an environment, and any bug that is discovered will be documented and fixed during development time.

**Work Policies**
	As a team we will hold each other accountable for any and all changes as well as offering support. As a group we know the importance of being able to work together to create a successful project. This includes, reminding each other of tasks to be done, not taking on too much work as an individual, discussing our strengths and weaknesses, being able to ask each other for help when needed, asking questions, communicating with each other and our sponsors and taking responsibility for our part in delivering a finished product.
Amaka has more experience working the more visual front end of a website and so she will be working on that to start with along with Luke whereas Hayden has more experience with the backend of a website and will begin his part of the project on that part. Though we have experience in different areas, this project will be used as an opportunity for us each to learn and grow our skills and knowledge in each area of web development. Over the course of this project we will each increase our knowledge in both front end and back end as we help each other to instill a successful integration of new information and features into the website. 

**Deliverables and Sprints**
_Sprint 1:_

Begin adding new country components

Detect additional sources of news for current and additional countries

Familiarize ourselves with code structure

_Sprint 2:_

Continue to add more countries to detected news sources

Continue implementation of new components

Begin Global Disinformation Index (GDI) implementation

_Sprint 3:_

Complete component implementation

Continue to add more countries to detected news sources

Continue to communicate with GDI/implementation of GDI guidelines for data

_Sprint 4:_

Complete country news ingest

Complete GDI implementation

Begin overall polishing of application

_Sprint 5:_

TBA (being left open for additional implementation from client/GDI)

_“Sprint 6”/Presentation:_

Submit and deploy completed product

Presentation of completed product


