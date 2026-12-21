# CS 250 Software Development Lifecycle: SNHU Travel Booking Tool

This repository holds my portfolio artifact for CS 250, the [Sprint Review and Retrospective](CS%20250%20Sprint%20Review%20and%20Retrospective%20-%20Joshua%20Beesley.docx) from my final project. SNHU Travel was a pilot for running Scrum at ChadaTech. I worked in each role (Scrum Master, Product Owner, tester and developer), and the review covers what was delivered, what worked and what I would change.

## Reflection

### How do I interpret user needs and implement them into a program? How does creating "user stories" help with this?

I start with what users actually say and then check what they mean. In this project, a focus group customer asked, "Why give me a tropical destination as a top 10 if I never go to the tropics?" I turned that comment into a story with a user, a task and a reason, and added acceptance criteria: destination types the user has never booked or selected are left off the list.

User stories help because they keep the focus on who needs something and why, and they give the whole team the same picture of "done." The acceptance criteria became the basis for test cases. Writing those tests also showed me where stories were incomplete. The top destinations stories did not say how destinations were chosen, what order they appeared in or what happened if a photo failed to load, and it was far cheaper to find that before coding. My first stories were also too broad to estimate or test, so keeping them small is something I have to work at.

### How do I approach developing programs? What Agile processes do I hope to incorporate into my future development work?

I build in small increments that can be shown and tested, and I ask questions early. When SNHU Travel shifted the product to detox and wellness travel partway through development, I only had to change the window title and the two methods that return each slide's photo and description. The code that moves between slides stayed the same.

In future work I want to keep:

- An ordered Product Backlog, so the most valuable work is done first.
- A written definition of done, with acceptance criteria and peer review.
- Short Daily Scrums built around a task board that is actually kept current.
- Regular Sprint Reviews with the client, so misunderstandings surface early.
- Sprint Retrospectives, so the team can fix how it works and not only what it builds.

I would also use a tool such as Azure Boards to keep discussions attached to their stories instead of buried in email. Agile has costs: the events take time, and it depends on an available Product Owner. I would size the process to the team and the project.

### What does it mean to be a good team member in software development?

A good team member makes the work visible and makes it easy for others to help. That means keeping the task board honest, raising blockers right away and asking questions that are easy to answer. When I needed decisions, I sent numbered questions to the person who owned each answer, suggested a default, gave a date and said what was blocked until then. A simple "yes" was enough, and everyone had a written record.

It also means respecting each role. External requests go to the Product Owner instead of straight to the developers, and testers are involved before coding starts, not after. Being open about problems, including gaps in my own work, matters more than looking like everything is on track.
