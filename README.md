# DriverPass-Portfolio
CS 255
Mariyah Sealy
12/15/2026

Summary of DriverPass project

DriverPass is a company that wants to help students prepare for their driving tests. Their client, Liam (the owner), explained that many students fail the test because they do not get enough quality training. DriverPass wanted an online system that lets customers sign up for one of three packages, take an online class and practice tests, and book, change, and cancel driving lessons with a driver and a car. The system also needed to let the owner track who makes changes to reservations, let drivers record lesson notes, and let the IT officer manage accounts and receive updates from the DMV. They wanted a web-based system, preferably in the cloud. My job was to collect these requirements in a business requirements document and then design the system using UML diagrams and technical requirements.

What I did particularly well

I turned a long interview transcript into clear, organized requirements that could be traced back to what the client said. In the business requirements document, I also compared the narrative schedule from the interview with its table and documented where they differed, so the project plan was accurate. In the system design document, I kept the use case, activity, sequence, and class diagrams consistent with each other, using the same names and the same rules throughout, so a developer would not have to guess what a part of the design meant.

What I would revise

I would improve the technical requirements section. Some of my numbers, such as the page load time, uptime, and the number of users the system should handle, are proposals that I did not confirm with the client. I would go back to Liam and Ian, ask what is acceptable, and replace my estimates with agreed targets. I would also add a diagram for the secretary booking a reservation for a customer, because that flow is slightly different from the customer's own flow.

How I interpreted the user's needs

I read the transcript for things the client asked for directly (like the activity report and the ability to disable a package) and for problems behind their requests (for example, the company was losing customers because of scheduling mistakes, so I made the system check driver and car availability before saving a reservation). I sorted these into functional requirements (what the system does) and nonfunctional requirements (how well it works, such as running on the web with backups and security handled by the provider). Then I turned each requirement into a part of the design: a use case, a step in an activity or sequence diagram, or a class and its attributes. It is important to consider the user's needs because a system that is technically correct but does not fit how people actually work will not be used, will cost more to fix later, and will not solve the client's problem.

How I approach designing software

I start by listening to the people who will use the system and writing down their needs in their own words before thinking about technology. Then I model the system from several views: use case diagrams to show who does what, activity and sequence diagrams to show how the steps flow, and class diagrams to show what information is stored. Using different views helps catch gaps that one view would miss.

In the future I would also:
confirm requirements with the client early and often, before building anything.
compare process and object models and choose a blended approach when it fits.
consider security, maintenance, and testing from the start rather than at the end.
keep documentation clear and consistent so that developers, testers, and future maintainers can all understand the design.
