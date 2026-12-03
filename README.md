# ASL Learning Platform

# Table of Contents

1) [Team + Abstract](#team--abstract)
2) [Project Description](#project-description)
3) [Use Stories and Design Diagrams](#user-stories-and-design-diagrams)
4) [Project Tasks and Timeline](#project-tasks-and-timeline)
5) [ABET Concerns Essay](#abet-concerns-essay)
6) [PPT Slideshow](#ppt-slideshow)
7) [Self-Assessment Essay](#self-assessment-essay)
8) [Professional Biographies](#professional-biographies)
9) [Budget](#budget)
10) [Appendix](#appendix)

# Team + Abstract

### Team
 - Braden Monnin, BS Computer Science + M.Eng. AI, monninbm@mail.uc.edu
 - Isaac Dowdy, BS Computer Science + M.Eng. CS, dowdyis@mail.uc.edu
 - Connor Slutsky, BS Computer Science, slutskcp@mail.uc.edu

### Advisor
 - Dr. Jillian Aurisano, Assoc. Professor, Computer Science, CEAS, UC, aurisajm@ucmail.uc.edu

### Abstract

ASL learning platform to help ASL learners practice signing and determine if their communication is effective. The learner to perform signs into their webcam, the web application would extract landmarks, and send the landmarks to a ML Model backend. The application would output the model’s predicted text, sign accuracy, and confidence from the learner’s hand signs so the learner can evaluate and adjust.


# Project Description

Beginner ASL learners often practice signing alone, with no way to know in real time whether they've formed a sign correctly. We propose a webcam-based computer vision tool that recognizes ASL fingerspelling and gives the learner instant feedback on accuracy, turning solo practice into guided learning.  


Also see [project_description.md](project_description.md)

# User Stories and Design Diagrams

### User Stories

US-01 (primary): As a self-taught ASL learner, I want to see an English text translation from the sign I just performed, so that I can confirm the system understood my intended meaning. 

US-02 (primary): As a beginner ASL learner, I want to receive visual feedback on my hand shape accuracy while practicing, so that I can correct my mistakes before they become ingrained habits.

US-03 (secondary): As a Deaf conversation partner, I want the system to catch improper finger positions and hand shapes, so that I can easily understand the learner when we communicate in real life.

US-04 (hidden): As a State Privacy Regulator, I want the application to immediately discard webcam frames from RAM after processing rather than saving the user's body and hand geometry, so that the software legally complies with strict state biometric privacy laws.

### Diagrams

![ASL Learning Assistant Block Diagram 2](/docs/high_level_design/images/asl_block2.drawio.png)


### Components

| Component | Purpose |
| --------- | ------- |
| Video Intake | Input webcam footage of user practicing signs | 
| Input Processing | Isolate landmarks from the webcam footage | 
| ML Model | Make sign predictions from the landmarks, output sign and confidence |
| Results Processing | Determine if confidence is high enough, and process sign accuracy from landmarks and predicted sign |
| Send Feedback | Outputs results to user, including predicted sign, confidence, and sign accuracy | 

### Traceability Matrix

| Req ID | Description | Design Component (D0/D1/D2) | Test Case |
| ------ | ----------- | --------------------------- | --------- |
| REQ-01 | Webcam permission check | D0: Frame Capture / Video Intake | TC-1, TC-2, TC-3  |
| REQ-02 | Display live view & stop session | D0: Frame Capture / Send Feedback | TC-3, TC-5, TC-6|
| REQ-03 | Extract landmark sequence | D2: Input Processing (MediaPipe) | TC-7, TC-8, TC-9 |
| REQ-04 | 1-second rest to complete attempt | D2: Input Processing | TC-10, TC-11, TC-12 |
| REQ-05 | Classify completed attempt |	D0/D1: ML Model | TC-13, TC-14, TC-15 |
| REQ-06 | Display English text | D2: Results Processing / Send Feedback | TC-16, TC-17, TC-18 |
| REQ-07 | Low-confidence warning message | D2: Results Processing (Confidence Check) | TC-19, TC-20, TC-21 |
| REQ-08 | Hand-shape accuracy feedback | D2: Results Processing (Shape Scoring) | TC-22, TC-23, TC-24 | 
| REQ-09 | Out-of-frame warning (> 1s) | D2: Input Processing | TC-25, TC-26, TC-27 | 
| REQ-10 | Explicit error handling | D2: All APIs / Send Feedback | TC-28, TC-29, TC-30, TC-31 | 
| REQ-11 | No persistent storage used | D1: Data Model (None) | TC-32, TC-33, TC-34 | 
| NFR-01 | Text displayed within 3s | D1/D2: ML Model + UI pipeline | TC-35, TC-36, TC-37 | 
| NFR-03 | Memory flushed after session | D1: Data Model / React unmount | TC-38, TC-39, TC-40 |
| NFR-04 | Errors are visible, not silent | D2: Send Feedback | TC-41, TC-42, TC-43 |
| NFR-05 | Prediction bound < 5s | D1: ML Model | TC-44, TC-45, TC-46 |

#### Also see: 
 - [User_Stories.md](User_Stories.md)
 - [D0](docs/high_level_design/design_d0_document.md)
 - [D1](docs/high_level_design/design_d1_document.md)
 - [D2](docs/high_level_design/design_d2_document.md)
 - [Requirements Doc](Requirements_Document.md)
 - [Technical Specification](Technical_Specification.md) 
 - [Test Plan](Test_Plan.md)

# Project Tasks and Timeline

### Task List

| No | Task | Component | Team member | 
| ---| --- | --- | --- | 
| 1 | Implement test MediaPipe prototype | Video Intake/Input processing | Braden |
| 2 | Research and identify best fingerspelling models | ML Model | Isaac |
| 3 | Build backend with fingerspelling model | ML Model | Connor |
| 4 | Transform MediaPipe output to match fingerspelling model | Input Processing | Braden |
| 5 | Test fingerspelling flow | Video Intake - ML Model | All | 
| 6 | Build pipeline to output backend results in UI | Send Feedback | Connor |
| 7 | Research and design ASL to text translator component | Results Processing | Braden |
| 8 | Build ASL to text translator component | Results Processing | Isaac |
| 9 | Research and design sign accuracy determiner component | Results Processing | Connor | 
| 10 | Build sign accuracy determiner component | Results Processing | Braden |
| 11 | Refine UI to output ASL to text translation, and sign accuracy determination | Send Feedback | Isaac |
| 12 | Research and identify best full-sign models | ML Model | Connor |
| 13 | Refine UI to include button switch for UI and full-sign models | Video Intake/Input Processing | Braden | 
| 14 | Refine backend to include endpoint for full-sign model | ML Model | Isaac |
| 15 | Build pipeline to output backend results of new endpoint to UI | Send Feedback | Connor |
| 16 | Refine ASL to text translator component to include outputs of new model | Results Processing | Braden | 
| 17 | Refine text translation component to include outputs of new model | Results Processing | Isaac |
| 18 | Test whole flow | Video Intake - Send Feedback | All |


### Timeline

| Task No | Task | Owner | Start | Completion | Dependencies |
|---|---|---|---|---|---|
| 1  | Implement test MediaPipe prototype | Braden|11/23/26|11/27/26|None|
| 2  | Research and identify best fingerspelling models | Isaac |11/23/26|11/27/26|None|
| 3  | Build backend with fingerspelling model ML Model | Connor |11/30/26|12/4/26|2|
| M1 | Final Design Demonstration | Milestone | December 2026 | December 2026 | None|
| 4  | Transform MediaPipe output to match fingerspelling model | Braden |12/7/26|12/11/26|1,3|
| 5  | Test fingerspelling flow | Isaac | 12/14/26|12/25/26|4|
| M2 | Partial Prototype Test (Internal) | Milestone | January 2027 (after winter break) | January 2027 | 5| 
| 6  | Build pipeline to output backend results in UI |Connor |12/28/26|1/8/26|5|
| 7  | Research and design ASL to text translator component | Braden |12/28/26|1/8/26|5|
| 8  | Build ASL to text translator component | Isaac |1/11/26|1/22/26|7|
| 9  | Research and design sign accuracy determiner component |  Connor | 12/8/27|1/8/26|5|
| 10 | Build sign accuracy determiner component | Braden |1/11/26|1/22/26|9|
| 11 | Refine UI to output ASL to text translation, and sign accuracy determination | Isaac |1/25/26|2/5/26|8,10|
| M3 | Full Prototype Test (Internal) | Milestone | Feburary 2026 | Feburary 2026 | 11 |
| 12 | Research and identify best full-sign models | Connor |1/25/26|2/5/26|8,10|
| 13 | Refine UI to include button switch for UI and full-sign models |  Braden | 1/25/26|2/5/26|8,10|
| 14 | Refine backend to include endpoint for full-sign model |  Isaac |2/8/26|2/19/26|12|
| 15 | Build pipeline to output backend results of new endpoint to UI |Connor |2/22/26|3/5/26|14|
| 16 | Refine ASL to text translator component to include outputs of new model | Braden | 3/8/26|3/19/26|15|
| 17 | Refine text translation component to include outputs of new model |  Isaac |3/8/26|3/19/26|15|
| 18 | Test whole flow | All |3/22/26|3/26/26|16,17|
| M4 | Full Test (Internal) | Milestone | March 2027 | March 2027 | 18 |
| M5 | Final Expo Demonstration |Milestone | TBA, Presumably April 2027 | April 2027 | 18|

#### Also see
 - [Task List](tasklist.md)


# ABET Concerns Essay

### Privacy Summary

All data related to the user - webcam footage, landmarks, predictions, resulting metrics, etc. will not be stored for longer than necessary. 

### Security Summary

If we choose to implement authentication and authorization, we will not incorporate default credentials, we can implement a basic form of MFA, we can implement API authentication with a JWT Token with an appropriate timeout, we will not commit secrets, we can configure HTTPS for extra security, and we can implement rate limiting to prevent DOS/DDOS attacks.

### Licensing Summary

The licenses we are using for all languages, frameworks, tools, and libraries we are using are all permissive and necessitates the inclusion of the licenses and appropriate notices in the repository. 

### AI-Use Disclosure

Generative AI tools may be used for drafting and code assistance, but was not and will not be used for design decisions or written analysis. In this project, the architecture, data model, priorities, and design rationale were all the team's own

### Design Constraints

Security - No storage of data beyond absolutely necessary for the functioning of this applicaiton

Ethics - The storage of data should be made clear to the user, explicit and informed consent should be given. We will avoid using external dependencies with known exploitable vulnerabilities. 

Diversity and Culture - We will design this application wtih clear feedback and usability to support the many types of users that can come to use this application. We will prioritize correctness of translation, appropriately filter inappropriate translations as necessary. 

Economic - The scope of this project necessitates spending as little as possible, and stresses the reliance on FOSS. 

#### Also See
 - [Ethics Statement](Ethics_Statement.md)
 - [Design Constraints Essay 1](/docs/individual_constraints_essays/individual_constraints_essay_connor_slutsky.md)
 - [Design Constraints Essay 2](/docs/individual_constraints_essays/dowdy_contraints_essay.md)

# PPT Slideshow

[Senior Design Final Presentation (PDF)](/presentation/senior_design_final_pres.pdf)

# Self-Assessment Essays

### Braden

For our team, dividing the work was largely taking on about a third of a given assignment to help the team where you can. This informal, modular approach worked well for our schedules, especially during heavy weeks. During some other weeks and assignments, we would take a more formal approach to dividing up the work. By working on pieces independently, we kept the project moving. 

For making decisions, we relied on a few infrequent but highly productive meetings to align our visions while using our group chat for smaller, day-to-day clarifications. Something to change moving into next semester could be transitioning to a prioritized Scrum-style task backlog. Having a list of tasks and having the other members review before closing out a design phase will keep us aligned.

I think I have made great growth this semester. The part that was always tough before this project was how to structurally start from the idea to get it capable of being ready to program. Throughout this semester especially when working on the assignments I felt more confident in drafting the designs and having everything prepared to feel ready to code it.

I am most proud of my work on the visual feedback loop. Fleshing out the payloads to support real-time UI feedback and best help the user made the idea of our app feel real and functional. One decision I would make differently would be deciding on when needs to happen for the ML model earlier. There was some time spent on if there is an open-source model that can be external or if one needs to be created. This is something that could completely shift around the project. The least certain part of our design is that some of it feels like it runs on a couple assumptions. If the assumptions are wrong, then we might have to tweak around some of the design. 


### Isaac

The way our team made decisions and divided work felt somewhat amorphous this semester. Most of our work this term focused on meeting the goals laid out in each assignment for the design of our project. We rarely formally divided up the work; instead, each person to work on the assignment focused on a piece, leaving a fair amount for the others. There were times when we divided the work more intentionally, but this was often based on constraints with our schedules. I think this approach was helpful because it let us each work at our own pace while being conscious to do a relatively even amount of work. In terms of making decisions, the big decisions happened in meetings, although we only needed to hold a few of these throughout the semester. It was good to create space to communicate when we needed it without wasting time by being overly regimented with how we scheduled meetings and made decisions.

There were some downsides to these approaches, however. The lack of intentionality created some confusion and the possibility for doubled work. In fact, there were times where the lack of proper division of work caused me to waste time working on the same thing at the same time as someone else. After this happened, I tried to be more conscious of letting my team members know when I started working on something rather than after I had finished.

Throughout this semester, I think I learned how to better work on open-ended projects. Part of the senior design experience is crafting, designing, building around your own, unique idea. Because of this, no lecture or assignment prompt could ever completely guide me on what to do next. I needed to make many of my own decisions. At first, this level of independence was a struggle. I am so used to being told exactly what to do since most classroom settings have strict prompts for assignments and projects. Over time, I learned how to be more adaptable. I realized that most of the prompts we were given in this course were intentionally vague to allow us space to customize each goal to fit our own project. The further our project came, I felt more confident and immersed in our design and started to feel more at ease when making decisions because I had learned to ideate with our project’s goal as the focus rather than an assignment prompt.

I am particularly proud of the high-level design work I did for the ‘Results Processing’ component of our application. Because our application flows in a pipeline, part of the design of this component was thinking about how to connect it with the components on either end. I wasn’t just designing an algorithm for the component; I had to design a functioning piece of a broader application. The component that I designed flows clearly between its connected pieces. There are some elements of this component that I remain unsure of, however. Some of our high-level design feels theoretical. We made plenty of assumptions in the design process that can only be confirmed in implementation. There is a possibility that some pieces of our design will need to be edited later if those assumptions are proved wrong. If I could go back, I would have liked to have decided on a specific ML model and training dataset earlier in the design process, because that decision was so critical for the rest of the design.


### Connor

For our projects, when it comes to dividing work, most of our work was first-come first-serve. If you were the first one to work on an assignment, you determine what part of it you could do, and you did (in your calculation) roughly a third of the work. Although it wasn't strictly regulated, it meant that we were doing roughly equal amounts of work. If you had time to do more, and if as a team we were running up pretty close to the due date, you could do more to help ease the workload a bit. Sometimes when there were multiple assignments due on the same week, we would each take an assignment (e.g. I took Assignment 8, and Braden and Isaac each took half of Assignment 9). As we start working directly on the project, our plan is to maintain a prioritized task list (similar to a Scrum backlog) such that as we have time to work on the project we can pick up a new task from the top. This should help as we each have busy schedules next semester. 

For making decisions, most of our core decisions were made at team meetings. Although we didn't have meetings as often as it was recommended, we often waited until a significant moment (such as during our design stretch) where we met and consolidated each of our visions for what the project would look like to a single defined vision. So, instead of meeting frequently to make small decisions, we would meet infrequently but make large, impactful decisions. Occasionally, if we needed input on small decisions, we would talk to each other before and after class started for quick questions, or we would also shoot a text in the group chat if we wanted feedback but not urgently. 

I feel that I grew significantly this semester. Working on a team project like this teaches a lot about communication, collaboration, the significance of planning and designing before doing, and discipline. Communication I feel was one of the things that I tried to work on the most, as I've been in previous team projects where our communication (including my own) wasn't as great and our results suffered. So this time around, I made sure to do things like shoot a quick text about completing an assignment or small decisions, even if part of me felt it wasn't necessary. It was also an exercise in collaboration, where I put a bit more effort into making sure I'm not working on the entire project alone, and that we're each pulling our weight (though I feel this team in particular was easy to work with in that regard). 

One of the decisions that I think I was most proud of was the design of the ML Model component in Design D1. I'm sure part of it was that I did it mostly my own (while my teammates worked on D2), but fleshing out what we thought was the most important component and illuminating what the functionality of the app would actually be like felt pretty good. A decision I think I would think about a little more could be the underlying framework we use for hosting the model. I chose TensorFlow because I gained more experience with that than PyTorch in my Deep Learning class, but near the end of that class I was struggling with TensorFlow a bit when PyTorch had features that would've made the tasks easier. It may depend on the models that we find (e.g. if we find a TensorFlow model then we'll have to use TensorFlow), but doing a bit more research on what we want to do and what each framework offers would be useful. And lastly, and most ironically, the decisions that I'm least certain about is the ML Model. It depends a lot on what we can find and how we can make it work, but it's make or break for our project if the ML Model doesn't work as expected. I'm not exactly sure how the models that we find get imported and if they're already trained or if they require training. If they require training, that could set us back weeks, and if the models are too heavy, that could lead us to fail our Nonfunctional Requirements and make our app more burdensome than helpful.  



# Professional Biographies

### Braden Summary

Braden has experience with Python, C++, .NET, Azure, and React from Co-Ops at Midmark Corporation and ITW Food Equipment Group as well as through University courses, and is pursuing a B.S. in Computer Science and an M.Eng. in Artificial Intelligence through UC.


### Isaac Summary

Isaac has experience with JavaScript, React, Python, C/C++, and Java from University courses and Co-Ops at Leonardo DRS and Missionary TECH Team, and is pursuing a B.S. and M.Eng. in Computer Science through UC.

### Connor Summary

Connor has experience with C++, Python, and JavaScript from University courses, and gained experience with Go, React, Docker, Git, Kubernetes, Agile Scrum, Power BI, and other tools from Co-Ops at Honda and Radiance Technologies. 

#### Full Biographies: 
 - [Braden Professional Biography](/docs/professional_bios/Monnin_Professional_Biography.md)
 - [Isaac Professional Biography](/docs/professional_bios/isaac-dowdy-bio.md)
 - [Connor Professional Biography](/docs/professional_bios/connor_prof_bio.md)

# Budget

There have been no expenses to date, nor donated items.

# Appendix

### Meeting Notes

#### 9/9/26 Meeting Minutes

##### Attendance

All three team members  

##### Purpose

Narrow down project topics and begin talking about advisor ideas  

##### Results

We narrowed down to ASL to text translator framed as a tool to help people learn ASL (see topic statement)  

Runner up ideas include the Scheduler, or interactive calendar. Framed as an improvement to when2meet.com, it could move commitments around dynamically if plans change, would need integration with existing calendars (outlook, google, apple), maybe include AI optimizations by learning other people's calendars when something would be best to schedule, can create plans considering others class schedules, and could potentially read from Discord/Slack to dynamically update calendars based on messages. These were all possible ideas, and not features, but IIRC none of us were super stoked about it as it didn't really stand out compared to existing applications  

Another runner up idea was campus navigation, which would help people find their classes and find the best route between buildings, but the bearcat app / my bearcat network already has a tool to traverse buildings, and it would be very difficult to traverse between classes as it would either be scraping building plans or tediously walking around buildings, plus it would be difficult to deal with construction or changing routes or rooms moving and that kind of stuff, so it was bumped down

the budgeting app and skill gap app (take in resume or curriculum, scan local job listings, and determine what skills you should work on or how to improve your resume to better improve your job listings) was also notable, but we would have to compete with chatgpt in terms of functionality so it wouldn't be much of an improvement to something. 

over the next week we'll separately research and investigate advisors, then share via text what our ideas were then start reaching out, one at a time


(taken by connor on 9/16)

--- 

#### 10/7/26 Meeting Minutes

##### Attendance

Braden, Connor, Isaac

##### Purpose

Talk about Assignment 5 (high level design), and start planning for Assignment 6 (due tomorrow) and Assignment 7 (due next Wednesday 10/14/126) (both detailed system design)


##### Decisions

 - Assignment 5
   - We combined the components in A5 from 9 to 5 (Video Capture, Input Processing, ML Model, Results Processing, and Feedback/UI)
     - This will reduce future workload, and simplify the components that were pretty similar
   - ML model may need enough development to be considered internal
     - Braden said he found some models, but they may not have everything that we need, so we may need to augment them
     - don't want too many of our components to be external. currently 2/5
 - Design
   - try to use existing ML model if possible - haven't found one that 100% what we want - e.g. max 250 ASL signs
   - MediaPipe - library/framework for hand tracker, some models that utilize it
     - html5 media devices api as input
   - web assembly - we can use this for higher processing for web browser stuff
   - we are settling on web browser for finalized deployment
     - don't have to worry about confusing OS system calls, don't have to sacrifice portability, seems to be relatively straightforward in terms of video capture, fits well into a client/server approach, gives us options in terms of either all javascript, or javascript and some backend (e.g. python)
   - PWA - multithreaded web app in browser - offline local application without .exe
   - github pages link to download everything and run on device - serverless
   - probably don't need to deploy it in cloud ever unless we love the result

##### Tasks

 - Assignments 6 
   - for A6, ML Model component is best
     - it will probably have a data component and algorithms that are asked by the assignment
   - I can do ML model by tomorrow
   - Isaac has some time in hte evening if i don't finish
   - Braden can help a little with research
   - get into submittable but not perfect state by tomorrow
 - Assignment 7
   - Braden can do send feedback and Isaac can do results processing
     - these assignments are not strict
   - I will continue to polish/expand ML Model
   - for external components - last, and whoever finishes their components first will do those
   - aim to finish A7 stuff by next wednesday
     - meet around same time
 - Aurisano
   - we talk to Aurisano a little a week after next week (10/21/26, ~220pm), and meet her and potentially schedule a meeting
     - office hours are right after class monday/wednesday
     - class is UI
 - Other tasks
   - i can fix the interfaces table for v2 - but low priority
   - i can create a github org and migrate repo to their - sometime soon
   

--- 

#### 10/21/26 Meeting Minutes

(Note: filled out on 11/18/26)

##### Attendance

Braden, Connor, Isaac, Dr. Aurisano

##### Purpose

Introduce ourselves to Dr. Aurisano and give an overview and a bit of feedback on our project idea

##### Decisions

In order to have it so the workload is relatively split up so that everyone gets a little bit of progress, we can maintain a prioritized to-do list. We itemize what we need to do for the project into a list of tasks, and organize the list so that the highest priority is at the top of the list. Then as we finish tasks, we communicate, then we pick a task closer to the top of the list. 

Aurisano is a fan of our project. It reminded her of [GestureGPT](https://arxiv.org/pdf/2310.12821), which is a model that can understand human gestures from a webcam and can translate those gestures to controls within an application (e.g. swiping to go to the next slide in a presentation). 

##### Tasks

Maybe, if our workload lightens up, we can begin constructing that prioritized task list.

--- 

#### 11/18/26 Meeting Minutes

(Note: filled out on 12/1/26)

##### Attendance

Braden, Connor, Isaac, Dr. Aurisano

##### Purpose

Get feedback from Aurisano on our final presentation.

##### Decisions

We will (immediately after this meeting), record a video on MS Teams to submit with Assignments 12 and 13. 

##### Tasks

See /presentation/Advisor_Feedback.md, but the core follow-up tasks were to stress the expanded access of learning ASL in our presentation, to emphasize the multi-model setup of the application in our presentation, and to be weary as we approach with a convoluted division of work that there may be difficulties in communication and long wait-times as tasks are split up and divided amongst team members. 



### Hours

See individual design notebooks for evidence of individual hours.

| Task | Braden | Isaac | Connor |
| ---------- | ------ | ----- | ------ | 
| Reach out to Form Team | 1 | 1 | 2 |
| Assignment 1 - Professional Bio | 2 | 2 | 2 |
| Idea Generation Meeting 9/9/26 | 2 | 3 | 2 |
| Assignment 2 - Team Formation/Project Description | 3 | 2 | 2 |
| Assignment 3 - Advisor/Constraints Essay | 3 | 3 | 2 |
| Assignment 4 - User Stories | 4 | 0 | 0 |
| Assignment 5 - D0 | 6 | 6 | 3 |
| Assignment 6 - D1 | 0 | 0 | 6 |
| System Design Meeting 10/7/26 | 2 | 3 | 2 |
| Assignment 7 - D2 + Peer Review | 6 | 5 | 4 |
| Assignment 8 - Task List | 0 | 0 | 8 |
| Meeting with Aurisano 10/21/26 | 1 | 1 | 1 |
| Assignment 9 - Req Doc / Tech Spec | 5 | 4 | 0 |
| Assignment 10 - Test Plan | 4 | 3 | 2 |
| Assignment 11 - Ethics Statement | 1 | 2 | 4 |
| Assignment 12/13 - Presentation | 4 | 4 | 5 |
| Present to Advisor Meeting - 11/18/26 | 1 | 1 | 1 |
| Assignment 15 - Advisor Feedback | 0 | 0 | 0 |  
| Fingerspelling Model Research | 0 | 5 | 0 |



**Braden Total:** 45 hours        
**Isaac Total:** 45 hours      
**Connor Total:** 46 Hours

### Links and References
 - [GitHub](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform)
 - [project_description.md](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/project_description.md)
 - [User_Stories.md](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/User_Stories.md)
 - [D0](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/high_level_design/design_d0_document.md)
 - [D1](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/high_level_design/design_d1_document.md)
 - [D2](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/high_level_design/design_d2_document.md)
 - [Requirements Doc](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/Requirements_Document.md)
 - [Technical Specification](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/Technical_Specification.md) 
 - [Test Plan](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/Test_Plan.md)
 - [Ethics Statement](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/Ethics_Statement.md)
 - [Design Constraints Essay 1](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/individual_constraints_essays/individual_constraints_essay_connor_slutsky.md)
 - [Design Constraints Essay 2](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/individual_constraints_essays/dowdy_contraints_essay.md)
 - [Braden Professional Biography](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/professional_bios/Monnin_Professional_Biography.md)
 - [Isaac Professional Biography](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/professional_bios/isaac-dowdy-bio.md)
 - [Connor Professional Biography](https://github.com/TeamBICSeniorDesign2027/ASL_Learning_Platform/blob/main/docs/professional_bios/connor_prof_bio.md)
