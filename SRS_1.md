# Software Requirements Specification
             for
## Provide human resource for any kind of job to do.
## Project Name: Superman
## Group No: 11

### Asif Al Rafi (1711819642)
### Sajan Mahmud Alvee (1610298642)
### Atia Rasul Akter (1513150642)
### Mohammad Munem Shahriar Hossain (1421206042)

### 22 November 2020






### * Revision History
### * Chapter 1
### * Introduction
### * 1.1	Purpose
### * 1.2	Intended Use
### * 1.3	Product Scope
### * 1.4	Risk Definition

### * Chapter 2
### * Overall Description
### * 2.1	User Classes and Characteristics
### * 2.2	User Needs
### * 2.3	Operating Environment
### * 2.4	Constraints
### * 2.5	Assumptions

### * Chapter 3
### * Requirements
### * 3.1	Functional Requirements
### * 3.2	Non-Functional Requirements

### *  
### * Revision History
### * Revision - Submit Date - Author(s) - Description
### * 1.0 - 22.11.2020 - Asif Al Rafi	Chapter 1 - Introduction
### * 2.0 - 22.11.2020 - Atia Rasul Akter	Chapter 2 - Overall Description
### * 3.0 - 22.11.2020 - Sajan Mahmud Alvee	Chapter 3 - Requirements
### * 4.0 - 22.11.2020 - Mohammad Munem Shahriar Hossain - Finale Version



# Chapter 1
# Introduction

1.1 Purpose:	Our project going to be a website which will provide human resource for any kind of job to do.

1.2 Intended Use:	Like, you need a house cleaner today, it will give you the path to contact the closest people from your location who are egger to do house hold chores. Your diver is not in work today. It will provide the closest peoples number, who are driver, with up to date documents and give you service. If you are new entrepreneur, then it’s for you. It will provide delivery man in less fees. In an office, you need aces transportation, it will provide transport in less fare.

1.3 Product Scope:	If you need to use this website, all you have to do, just register via
phone number   and confirm it by email. For service providing portion, all people will 
be registered with NID or passport copy.

1.4 Risk Definition:	All people will be registered with NID or passport copy, So no safety issues.

# Chapter 2
# Overall-Description

Perspective:
By introducing new feature to the system we can solve the problem of handling a huge amount of people. It can save an enormous amount of time and reduce hassle and be very beneficial for all the people. Giving more central to the people will reduce the time of the whole process of registration. This software is highly efficient become it is user friendly and people of any age can use this. This software will promote online service system and make our life. 

2.1 User Classes And Characteristics:
The new version of superman will consist of the following features. 
1. The function of the software includes register via phone number and confirm by Email.
2. For service providing portion all people will registered with NID or passport copy, So no safety issues.  
3. The Software will be designed friendly 
4. Our first and foremost goal is to make it very easy for any people that will be easy to use through the device. 
5. People can make their already difficult life easier by using Superman. 


2.2 User Needs:
The software will be operated by various types of users. This is going to be a software  which will provide human resource for any kind of job to do. If someone need a hare cleaner today. It will give than the path to contact the closest people firm his location who are egger to do household chores and the user will simply see the peoples location will manage the website through updating customers information.
2.3 Operation Environments:
	Computer 
	Mobile 
	Laptop
	Tablets
	Any operating system that supports web browser.
The system will run on all operating systems and all modern browser. 
2.4 Constraints: 
The software runs on the basis of internet so the user must have a strong internet connection in order to use it. Because of low speed internet there can be issues in updating current amount on screen. 
2.5 Assumptions:
We have made assumptions that the user have computer and internet operating knowledge and understands the English terms like done/cancel etc. 

# Chapter 3
# Requirements

Functional requirements may involve calculations, technical details, data manipulation and processing, and other specific functionality that define what a system is supposed to accomplish. Behavioral requirements describe all the cases where the system uses the functional requirements, these are captured in use cases. Functional requirements are supported by non-functional requirements (also known as "quality requirements"), which impose constraints on the design or implementation (such as performance requirements, security, or reliability). Generally, functional requirements are expressed in the form "system must do “. while non-functional requirements take the form "system shall be required." The plan for implementing functional requirements is detailed in the system design, whereas non-functional requirements are detailed in the system architecture. 
FUNCTIONAL: A typical functional requirement will contain a unique name and number, a brief summary, and a rationale. This information is used to help the reader understand why the requirement is needed, and to track the requirement through the development of the system. The crux of the requirement is the description of the required behavior, which must be clear and readable. The described behavior may come from organizational or business rules, or it may be discovered through elicitation sessions with users, stakeholders, and other experts within the organization. Many requirements may be uncovered during the use case development. When this happens, the requirements analyst may create a placeholder requirement with a name and summary, and research the details later, to be filled in when they are better known. 
Here for our project, Name is “Superman”. We will do it by HTML and CSS. It will be a project based of website or workers free platform. which will help through elicitation sessions with users, stakeholders, and other experts within the organization. 
NON-FUNCTIONAL: Non-functional requirements are often called "quality attributes" of a system however there is a distinction between the two. Non-functional requirements are the criteria for evaluating how a software system should perform and a software system must have certain quality attributes in order to meet non-functional requirements. So when we say a system should be "secure", "highly-available", "portable", "scalable" and so on, we are talking about its quality attributes. Other terms for non-functional requirements are "qualities", "quality goals", "quality of service requirements", "constraints", "non-behavioral requirements” or "technical requirements"] Informally these are sometimes called the "ileitis", from attributes like stability and portability.
Secure log in: Users can get to the login page by:
 o Clicking on the login link on the site or from an email or another site. 
o Attempting to go to a logged in page without being logged in.
 o Making a request to a logged in page after the session has expired. 
• The login page needs to know where to send the user after successful login.
 • Input can include a username, password, pre-login cookie, anti-CSRF token, CAPTCHA, and even a second factor such as an RSA token.
Highly availability: To create a highly available system, three characteristics should be present:
1.	Redundancy
2.	Monitoring
3.	Failover
In general, a high availability system works by having more components than it needs, performing regular checks to make sure each component is working properly, and if one fails, switching it out for one that is working.
Portable :We can’t undertake any work for you without knowing some basics about your application. So we conduct a fact finding exercise.
We may have already done this for you by providing a full risk analysis for your web application. If so you’ll already know that our report service results in a comprehensive analysis of your current system, providing recommendations for improvements prioritised by the risk to you or your users. This includes server & application security, coding practices, monitoring, web application disaster recovery as well as the infrastructure around your application that enables new features to be added, to include: how are feature requests handled, where does the code get stored & how are deployments made?
If we have not already done this for you then we’d draft a simplified version of this document with a focus on the current hosting as well as the development workflows.
Armed with either of these reports we’d then have a good enough understanding of your system to make any required architecture improvements.
Development architecture
The first thing we do is get you a robust development version of the website that can be used by any competent developer to ‘spin-up’ a fully working version of your system ready to be developed on by them, using their computer and their favourite development tools.
The development system makes use of high quality free and open source software that will work on any modern operating system such as Apple’s OSX, Microsoft’s Windows or any newer version of the Linux desktop, like Ubuntu or CentOS.
By running a single command the servers are created as virtual machines, all server packages are installed and the system is configured to accept your application. Any databases are created and populated with test data and the application’s code is then loaded onto the machine.
Your developer is thus presented with your full application running on their machine and, most importantly, the version they have to develop against is identical to the version running on your live server, right down to server operating system and specific software package versions. It’s a full mirror image running on their computer.
Hosting
You’ll already have hosting for your live application. If there have been no problems found with this then we’d continue working with your current set-up as-is.
If we find that the server – or indeed multiple machines for a more complicated set-up – require some improvement, for example the operating system or packages are quite out of date or because there is more than one version of the application running on the same machine, then we may suggest that the application is migrated to a new machine so we’re starting from a clean slate.
We are not wedded to any given hosting provider and have no vested interest in recommending one provider over another. As long as they can provide you with a secure hosting environment, good and timely support when it’s needed and ideally management services like regular patching and back-ups then we are happy to work with your current supplier.
If you are unhappy with your hosting provider or they are found to not deliver what we’d consider to be basic services then we will provide you with some cost effective recommendations.
Assuming that we’re sticking with your current hosting provider we would now use our provisioning scripts to create you a production (live) version of your web application.
Provisioning scripts
The development server is created – provisioned to use the technical term – using scripts crafted by us to build a mirror of your production environment. Once these scripts are written and are proven to be working we will then optionally re-use them so that we are able to run the same routines on your production hosting. This will make sure that all packages are installed, with the correct versions.
As well as removing error – we know that the servers are identical because they’ve been created using the same routines – you will now always have the ability to quickly build a new machine should the worst case scenario happen and a server needs a complete re-build. There is no second guessing, no getting tripped over about an undocumented configuration option, it’s a simple re-run of the same routines used to build the developer’s version.
Version control
Version control allows multiple developers to work on the same application, even on the same feature, at the same time without having to worry about over-writing other people’s changes. It also means that a detailed log of any code changes is available and makes possible ‘rolling back’ to previous, known to be working version of code should a bug subsequently be discovered in a newer version.
Version control is essential for any modern web application and if it is not currently being utilised we will suggest a cloud based provider that you can use to securely store your code so that it can be accessed by any developer with an internet connection.
As with your hosting you will directly pay any licence fees to the provider and we’d get it all set-up for you.
Test server
It is a basic requirement for any modern web application to have a test version of the system to allow you to check any changes that are made to the system before putting them live.
If you don’t already have a test version of your system we will get you one set-up. This will be a simple task as we will once again re-use the provisioning scripts already built for production and development.
You will pay any additional hosting fees for the test server directly to your current hosting company and we’ll then get it all set-up for you.
Build scripts
Once a new feature has been developed or a bug has been fixed then those changes need to be deployed. Firstly to the test server and ultimately to your production server.
Manual deployment using a tool like a secure FTP program is prone to error. Files can be missed, or placed into the wrong location and this can be hard to debug. It’s also slow and can sometimes leave an application in ‘limbo’ state with the application ceasing to function and reporting errors to your users until all of the new files are deployed.
To remove any chance of errors we create scripts that will deploy changed code directly from your version control system up to the relevant server. Once all the files are transferred, backups are created of the existing code and database and then the web server software is re-pointed to the updated code location.
This approach also ensures that the system can be quickly reverted to the previous version if problems do occur with the new release after deployment.
Feature backlog
Any complex system will usually have a list of new required features or bugs that need removing. You may currently track these using a word document, a spreadsheet or even in something that your developers have put together for you.
The problem with tracking enhancements – your feature backlog – with these methods is that it can be difficult to share and most importantly collaborate on them.
We advocate using a professional issue tracking system that not only allows all relevant stakeholders to view and prioritise the most up to date list, but to also clarify any points that are unclear. Not only does this mean that there is a healthy flow of communication around any new feature or fix, but that there is a single, centrally stored narrative relating to each change to your system that can always be referred back to.
We can provide you with access that we can get an account set-up for you in your name. The former option is free for ongoing clients with support or development retainers and the latter would require you paying a licence fee directly to the provider, we’ll then get it set-up for you.
It is worth noting that with the former option it is possible at any time to export the entire feature list and any comments to a new instance in your name. This means that whilst working with us you could benefit from reduced licencing fees but should you build your own team in-house or simply decide to switch to a new development provider, you are not tied to us.
Migration (optional)
By this point you’ve got a working development, test and new live server with provisioning (server creation and configuration) scripts, deployment (build) scripts, a version control system and a place to store your feature requests.
If we’ve built you a new production machine then the last thing that we need to do is to migrate to the new system. This is a relatively straightforward exercise. We’d have the old and new systems running side by side and we simply make a switch so that  points to the newer system.
This re-pointing will not affect any email services or other websites that you might own, the only change made is for the location of the application that we’re working with.
Handover
Once the  exercise is completed we will provide you with simple documentation that will cover:
•	How to get the developer’s system running
•	How to deploy changes to test
•	How to deploy change to live
•	The various locations of the different systems (remote hosting, version control, feature backlog)
This documentation will be suitable for any competent developer to use to work with your system.
Ongoing support
You’ve now got a fully portable production system that can be worked on by any developer.
If you decide to use our services for ongoing support or maintenance then we can offer contracts that mean you have us available for as little or as much as you need us, when you need us. We can work with your existing suppliers and if required share any development work with other providers.
We can also act as a ‘bridge’ between your business and other technical suppliers. We’d take the lead in any new feature enhancements and, where specified, share this work amongst your developer pool, be that internal or external. If there is a problem with your live application you simply call us and we’ll liaise with any required external suppliers to ensure that the problem is rectified.

# Appendices:
Our website which will provide human resource for any kind of job to do. So, if you have Any kind of problem in your daily work, one solution, you need to use our Superman !


