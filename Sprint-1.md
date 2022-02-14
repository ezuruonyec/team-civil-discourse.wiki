Luke Bonner
Chiamaka Ezuruonye 
Hayden Garrett
February 13th, 2022

                                                                      Sprint #1 Report


Intended Progress 


For our first sprint our goal has been to be able to get the program running as well as work on updating deprecated code within the platform. The code we’ve been supplied with contains many older libraries and components that have made it very difficult to run the website and view any changes we’re looking to implement. Older updates that were intended to be revealed in past iterations of the platform are just now being discovered and we intend to expound upon those changes as we work on the development of the website. That being said, we have been doing what we can to start working on finding ways to implement additions to the website such as updates to the deprecated code and figuring out where we want additional features like interviews and articles to go within the platform. 


Progress Reflection 

As a team we have been working together to figure out where we want this project to go and how to make our goals happen. Though only one of us is able to view the project fully, as we implement updates we are doing what we can to help each other and meeting with our project sponsor weekly as we collaborate on this assignment.
 
Amaka is currently working to get the project up and running on her end, but in the meantime has been looking into the code supplied and intends to implement interviews within the main website and country details. She has enjoyed being a part of this team and learning the ins and outs of web development whilst working on this project and analyzing the code provided from past teams. Though her web development experience is minimal, and the code given is difficult to understand easily, Amaka has been allocating time to learn the details of HTML, CSS, and Javascript as well as how our user interface has been implemented using React. 

Luke has managed to get the project running locally, and has managed to see some of the goals for professor Lowenstein realized.  His current main focus is adding additional countries to the supported headlines algorithm.  This algorithm is being hosted on AWS Lambda and will not be seen in code or committed to the repository in its entirety (an updated version of the deprecated news.py file will be committed in a later sprint to represent the progress on the AWS side of things.  Most of the time spent during this sprint was to get everything in line for further development of the application, and attempting to acquire information to both help his teammates, and speed up the development process on his end.  This information was acquired through conversations with IS/CS professors for software conflict resolvement, Professor Lowenstein for development direction/client input, and the previous team lead (James Weitzmann) for commonly encountered issues and the workarounds that he and his team found.  Ultimately, Luke found that there are even more issues with this project than initially thought and has begun to chart a path to fix everything possible. 

Hayden has had issues with running the project locally. After dedicating his time to organizing the required packages and updating deprecated packages and code, he is unable to get the map to display even with no errors or warnings. His current focus is to create a more simple foundation for him and his teammates to expand the web application. He intends to meet with a GVSU computing professor to determine the correct way to get the project running and spend time himself eliminating unused resources in the application. While Hayden is currently gaining web experience in a Web Application course, he is also utilizing free tutorials to gain familiarity with the React framework.

Problems Encountered

For Amaka, the main issues that have been encountered have to do with being able to run the platform on her computer. The deprecated libraries and older content has made it very difficult to get the website going on her system, however she has visited another professor for assistance and hopes to get things up and running by the end of this week. In addition, some of the code provided for the platform has been challenging to decipher, which is being addressed in meetings between Luke and the GDI so that the three of us are better able to understand how the website was constructed from the ground up and how we can continue to add to it over the course of the semester.

For Luke:

Interviews are not currently available, and will be acquired later in the semester

GDI has not locked down a definitive date for when they will have their information available to us, this will need to be addressed soon.

AWS lambda/EventBridge/NewsAPI interaction is…fragile.  Implementation will be slow and filled with less than optimal solutions in order to keep it free.

Will have to talk to professor Lowenstein about potential fees should the application get a sudden surge of attention,  with extreme amounts of traffic 
this could get extremely expensive to the registered card within AWS.

The front end developer will have to prototype solutions to try and lock down a data decision from GDI.

Due to the packages being extremely outdated, James Weitzmann hinted that it is likely we will all encounter different issues with getting the project to run locally.

There are many issues with outdated assets/packages that will either need to be addressed or worked around.  Most will likely need to be worked around.

For Hayden

Outdated packages and deprecated code with little comments on functionality

Issues running the application on a local environment 

Interviews will be coming in toward the end of the project 
 

Projected Progress

As we continue to work on this project Amaka hopes to get interviews officially included as soon as they are provided, which is projected to happen by the beginning of March. We will be working on getting the framework for that setup in order to make that transition smoother as well as continuing to familiarize ourselves with the website's code and implementation. As her knowledge increases and further access to the website is gained, Amaka hopes to increase her productivity as she aims to help implement other features and help her teammates in finding relevant articles, working on algorithms, updating deprecated elements, and improving the platform’s user experience in accordance with our sponsor’s wishes. 
 
Luke now has a clear direction for including further headlines for other countries.  He intends to start adding English speaking countries first, with curated news sites from Professor Lowenstein and anyone that he deems suitable for the task.  Luke hopes to get 25 countries added to the headlines a week, but doubts that will be achievable due to the curation and, eventually, translation process.
Hayden hopes to get the application running and then make the necessary changes to packages and deprecated code for his teammates to have a cleaner foundation. Afterwards, he is going to assist Luke with providing English speaking countries news headlines to view about disinformation. With the anticipation of confirmation from GDI to post their country level reports, he and his teammates will create a new page to view this report.

Updated Burndown Chart

Changes that have been pushed to our working branch have mostly been updates to the website at hand in order to get things to run on our computers. The older, deprecated content has definitely delayed some of our plans but we are working to correct them and get to pushing new updates towards the platform as we continue to work on this project.   



Potential Issues for Sprint #2

Updating deprecated code

Implementing design and algorithmic changes

Create base webpage for GDI report

Updating old HTML to include GDI page and report

(most of the problems encountered by luke will be continuous issues throughout sprint #2 and beyond. This project has many bugs and deprecation issues)


Teamwork Reflections


As our project has unfolded we have been able to come together to work on assignments and figure out how we would like to proceed over the course of the semester. We will be communicating with each other more as the semester proceeds and we continue to make progress. Thus far, Amaka has enjoyed being able to learn more about web platform development through this project, and intends to further her knowledge as she works on this platform with her teammates. Amaka will continue to work in interview implementation, after which she will work on including additional country articles, news outlet information and other map features. She hopes that the team will communicate with each other more and assist one another as this project continues to develop.
 
Luke has begun the deep dive into the services available through AWS.  For this project that is Lambda, E3 (and boto3/bucket applications), DynamoDB, and Cloudwatch.  These applications are being used to fill the information for both firing the code’s events, updating the api calls for the country information, and storing information for later use by the application.  AWS is a massive service and being able to learn parts of it will no doubt be incredibly useful for applications in later career situations.  Eventually this will include Heroku and EC2 when we get to the deployment phase. 

Hayden has enjoyed working with his teammates and Dr. Lowenstein to improve the Global Civil Discourse Map. While his team has been very responsive and proactive, he believes that more collaboration and in-person meetings would help eliminate potential issues and increase expansion of the application. The team has differing levels of knowledge in web development, but have been communicating often to clear up any confusion in our project.


Conclusion

So far the team has been able to update parts of the deprecated code, uncover previous intended updates and changes from prior teams, as well as analyze the code. We have created our own clone of the code given and initiated a separate branch for all the code that needs to be updated as the project continues. We are seeking assistance from other GVSU professors within the school of computing for all of us to be able to run our platform as we work to improve it over the course of the semester.  