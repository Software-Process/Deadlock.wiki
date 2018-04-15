


## January 19th:

* Time: 11:00-13:00
* Who was there: The whole team.
* Meeting purpose: Outlining the project goals

Main features (2nd sprint)

3 pages: Main page, ask a question page, individual question page.
Ability to post a query (question), button on the main page, redirect to “ask a question.”
Ability to comment on a post (solution), individual question page.
Ability to approve a solution, individual question page.
Ability to upvote and downvote any proposed solution, individual question page.
All of the questions/answers to be stored in a database, with nodeJS.
Persistent user database, login and register boxes on the main page.
*incorporate bootstrap, if necessary.

Secondary Features (3rd sprint+)
Ability to include keywords with a question.
Searching the website by keyword.
Registration page.
Long-term

Additional features
Terms/user agreement. FAQ, About Us page. 
○ Ability to customize profile icon 
○ Ability to keep track of user score, up votes and down votes 
○ Ability to build reputation/rank 
• Ability to sort posts (based on time, number of replies, number of up or down votes, etc) 
• Ability to post formatted code (like discord/github) 
• Related topics and questions section (specific software, specific language, specific service, etc) 
• Links to relevant articles repository (w3school, MIT lectures, leet code, hacker rank, halite, ) 
• Ability to attach and download files from posts w/ formatting 
• Ability to share posts (short link, title, description and thumbnail) 
• Manage duplicate posts (or link to solutions) (bot) 
• View counter for each posts 
• Sort solutions with the highest solution up votes at the top 
• Pin 📍 location Google map api

## January 24th:

* Time: 11:00-13:00
* Who was there: The whole team.
* Meeting purpose: Finalizing Sprint 1 and Sprint 2 outlines.

### Sprint 1 
3 pages, the main page with a select query to the database, one with a simple text box to submit something to the database (ask), one a sample individual question page with some text. Main page will link to the others. Nothing else, just needs to show that the database works. 

User stories: main page and its links (2), individual question (1), ask a question (1), bootstrap (1), database connection (2), queries (1). 

Sprint 2 (skeleton of website):

Website:
index page (list of questions, “hot questions”, total score (all done using mongodb queries, bootstrap where applicable)) - 2 people.
ask a question page (textbox, connection to add entry into database) -1 person
individual question page (can submit a reply to a question (for example asking for clarification, a partial answer, or just a link to a tutorial), a potential answer to the question, or a reply to an answer (with pitfalls or whatnot)) -2 people
database should have tables for questions, replies and scores. The queries for those should be written – 2 people. 
Login box, registration page, about us, FAQ, The login functionality will be added in sprint 3, the logins/reg shouldn’t have any functionality.  -1 person

## January 29th 
* Time: 15:40-16:00
* Who was there: The whole team.
* Meeting purpose: To clarify the plan for Sprint 1.

The team went over the tasks of Sprint 1 and agreed upon them.
Team members chose whether they wanted to work on the backend or the frontend tasks for the Sprint.

## January 31st 
* Time: 10:00-11:00
* Who was there: Dmitry, Kevin, Michael, Pierre, Suzanne, Panorea. (Vineet and Georgik could not attend due to scheduled co-op interviews)
* Meeting purpose: To clarify team organization.

Two over-arching teams, front-end and back-end.
Every sprint rotate team lead, and members can switch teams between sprints to make sure that everyone works with all parts of the code. 

One person per meeting will take minutes to be summarized on the wiki.
Issues will contain several tasks that can be assigned to multiple people.

In the future, tasks will be created by team leads and should have an hour estimate.
User stories should be created by the Scrum master, and edited by the team leads. 

## February 2nd 
* Time: 11:15-11:45
* Who was there: The whole team
* Meeting purpose: Sprint 1 recap meeting.

High-level review of Sprint 1, related to team functioning, areas to improve and adjustments following meeting with customer. 
Going over comments by the customer, reviewing documentation procedures. 

## February 7th
* Time: 10:15-11:45
* Who was there: The whole team
* Meeting purpose: Sprint 2 detailed task assignment, Sprint 1 grading review. 

Reviewing the areas to improved following reception of Sprint 1 grade. 

Database (mongoDB) should be accessed using Express.
Travis CI should be functional.

Database access requires questions to be in a form and use a submit function (GET/POST)
Front end query linking details
* ask a question: tags, question type (API, html, code formatting...)
* Index page: formatting data returned by database (ID as link, score)
* individual question: formatting data returned by database (detailed info) 

## February 9th

* Time: 10:15-11:00
* Who was there: The whole team
* Meeting purpose: Finalizing Sprint 2, preparing Sprint 3 task assignment from the backlog.

Question/answer submission should be done through a modified HTTP (POST into PATCH) request.
Voting should be done in the same way. 
Question schema should be a nested list with a list of replies and scores. 

Sprint 3 should have code refactoring, login/registration system and user profile. 

## February 14th

* Time: 10:15-11:15
* Who was there: Dmitry, Vineet, Kevin, Pierre, Panorea, Suzanne (Georgik and Michael had rescheduled classes)
* Meeting purpose: Sprint 3 task assignment.

2 teams, focus on back-end functionality.
2 people front end, code refactroing and userpage presentation.
6 people back end, user profile, login, registration and testing.

login should be done with a header reminder to the user and storing already answered questions.
The questions should be sorted whenever the user looks for specific tags.
The user should also have a reputation tracker associated with the account.
The search results should search for tags and keywords.
The user should be able to modify the profile's information.
There should be a test to verify the functionality of the website.
Once the user logs in, the website should remember of which user it is logged into.
user profile front-end and back-end should work close together, as it is the biggest part of sprint 3 (making the link between the website and the database) and has mutliple layers of functionality. 
Code refactoring is necessary due to different coding styles, unused dependencies and comments. 
The front-end team is now changed to Dmitry, Vineet, Suzanne and Georgik.
The back-end team is now changed to Pierre, Panorea, Michael and Kevin.

## February 28th

* Time: 10:15-10:35
* Who was there: Everyone
* Meeting purpose: Clarify some Sprint 3 tasks, start Sprint 4 task discussion.

User profile should have 2 separate pages, the main page and the user page. 
Testing should focus on server responses to queries.
Sprint 4 should include searching questions and answers. 

## March 2nd

* Time: 10:15-11:30
* Who was there: Everyone
* Meeting purpose: Post-meeting with TA discussion, finalize Sprint 3 assigned tasks, discuss encountered issues, discuss Sprint 4 feature list. 

Testing framework should be switched from Jasmine/Karma to Mocha, to make debugging easier, and ensure that less middleware is used where appropriate. 
Login functionality should be done with Passport, an appropriate Node.js package.

Sprint 4:

Different types of users:
- Admin, can create and delete users, switch roles of users, delete questions and answers.
- Moderator, can edit questions and answers.
- Recruiter, can view a list of most experienced users per language/framework. 
- User, can post questions, reject/accept answers, view job listings, edit profile.
 
Keyword/tag implementation, include in questions and search. 
Question body should have the option of formatting a block of text as code.
Ability to attach files along with a question/answer. 
Notifications for users that have posted a question, that a new answer has been submitted.
Notifications for user that have posted an answer, that the answer has been accepted or rejected.

## March 6th

* Time: 15:20-16:20
* Who was there: Everyone
* Meeting purpose: Subject: Status of tasks and delegation of additional tasks to team members.

- Kevin: Help Panorea, protected routes
- Panorea: user profile page schema, population of data, question schema (populated from db), accepted/rejected
- Pierre: Acceptance testing
- Georgik: Acceptance testing
- Vineet: Design patterns
- Suzanne: Database unit tests and simple JavaScript tests
- Michael: Architecture block diagram, fixing upvote/downvote bug
- Dmitry: User stories for S3(with help from Kevin if necessary), User stories for S4, backend coding style enforcement, help Vineet, help Kevin/Panorea

## March 9th

Time: 11:25 - 12:00

* Who was there: Everyone
* Meeting purpose: Sprint 4 assignment of tasks. 

- quick review of everything done in sprint 3 and the rubric to make sure all requirements are done.
- Small discussion about the concrete plan of what will be done throughout sprint 4. 
- Quick reminder to everyone in the meeting to take a look at the wiki to ensure the code quality is up to standard. 
- Prioritizing: 1. Keywords and tags
- 2. Voting
- 3. Registration validation
- Assigning people to tasks:
- Quality of code: one person backend, one person front end.
- Directory package structure: one person
- Acceptance testing: one person
- Quality of test code: one person
- Enforce of planning: one person
- Features: two backend, two front end
- Accepting/rejecting, fix voting: Michael
- Keywords/tags: Vineet and Pierre 
- Unit tests: Suzanne
- Acceptance testing: Pierre
- Enforcement of planning/ quality of code/coding style/uml Kevin and Panorea 
- Repo: Suzanne
- Login validation: Dmitry
- Notification: Dmitry
- Job listings and rankings: georgik 
- Questions: What should the uml look like?

## March 16th

* Who was there: Everyone
* Subject: review sprint 3 grading

 Start time: 11:40
 End time: 12:20
Topic discussed:
- code quality improvement,
- making sure all commits are referenced
- review of the progress of everyone

- decided to remove all front end JavaScript code and making it back end
- michael changing architectural diagram to MVC type structure
- only testing required by Suzanne is for the node routes to make sure they are well directed
- removing the route to questions.js, javascript front end questions-prompt.js, questionfrontend.js
- deciding what type of UML diagram specifications are required
- Vineet investigating dictionary implementation in schemas for tags
- avoid to use console.log in the code of the project at pull request
- admin exclusive access and company job pages are implemented on the website
- a guideline for code review will be made to enforce structure
-t ask of restructuring the scoring functionality of the questions assigned to Michael, testing Which object should keep track of the score either on the user schema or the question schema
- Restricting the amount of users that can be accepted or rejected task to Michael
- possible external user page assigned to Georgik
- attempt to work on the notification system by Dmitry

## March 19th

* Who was there: Dmitry, Vineet, Pierre, Panorea, Suzanne, Georgik, Michael (Kevin had a ceremony to attend)
* Subject: finalizing Sprint 4 tasks, last-minute adjustments  
* Start time: 13:30
* End time: 14:00

- 3 user types, user, company and admin. Admin can create and approve company accounts. 
- Job descriptions will be hosted on our website.
- additional verification to be implemented in the user page
- individual question page to have background colors for accepted/rejected answers

## March 21th

* Who was there: The whole team
* Subject: more last-minute adjustments, workflow for the rest of the day.
* Start time: 10:00
* End time: 10:30


- stand-alone tasks, such as diagram or documenting can be done until the deadline.
- all feature implementation should end at 21:00 
- all issues should be closed at midnight, except last-minute bugs that cannot be fixed due to timing constraints.
- all acceptance testing should be done as soon as the user stories are complete, to allow time for debugging if necessary

## April 9th

* Who was there: The whole team
* Subject: Project report and presentation
* Start time: 15:30
* End time: 17:00

### Final tasks:

- Kevin - Linting
- Suzanne - Linting help
- Suzanne/Vineet/Panorea - finish testing
- Michael - bug fixes (arrows, color of tegs)
- Pierre - finish acceptance testing
- George - sorting, picture
- Dmitry - Linting help, notifications, general testing

### Report

- Michael - architecture (switch to MVC)
- Vineet - design pattern (switch to Observer), Code style
- Panorea - Infrastructure (why use the framework)
- Dmitry - Infrastructure (why didnt use alternatives), CI
- Georgik - Velocity, adding standalone tasks
- Kevin - Naming convention, static analysis
- Suzanne - Unit tests
- Pierre - Acceptance tests

### Presentation

- Georgik, Pierre - Purpose, how to make money, how is it safe...
- Dmitry - Framework
- Suzanne - testing, user story (tags)
- Vineet - user story (tags)
- Kevin - lesson learned
- Michael - Architecture
- Panorea - Summary



