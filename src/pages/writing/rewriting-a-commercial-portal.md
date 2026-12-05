---
layout: ../../layouts/Page.astro
title: What I needed to know before a rewrite
date: "2026-12-04"
featured: true
description: The old portal was also a record of how people worked. Reading the code only got me part of the way there.
---

Rewriting a commercial billing portal is the hardest project I’ve taken on. I was the sole developer. I could trace a request through the old application and explain exactly what it saved. The harder question was how someone got there on an ordinary workday.

Here’s a fictional example. A librarian opens Tuesday on a calendar and books a room. The booking form already knows it’s for Tuesday. Years later, someone rebuilds the form. It still has a room, a date, and a Save button. It opens with today’s date.

I can test both screens, type Tuesday into both, and get two identical bookings. I can even do a convincing demo that way. The librarian is the one who will discover the difference, because the librarian has no reason to type Tuesday.

## Start one screen earlier

That’s the habit I took away from the rewrite. Before I compare two forms, I want to see the screen that led to each one. What did the person already choose? Which of those choices does the next screen remember? Then I follow the result far enough to see where the work ended up.

## Decide what evidence would change your mind

For the booking example I’d compare three things across versions. Which date was selected on entry? Which date travelled with the save request? Where did the booking appear after reopening the calendar? Those observations point to different fixes. A wrong date on entry sends me back to navigation. A correct date on screen followed by the wrong one in the request sends me to the form. If both are right, I can start at the server with a specific booking to trace.

There’s a judgment call here too. Old software contains accidents as well as business rules. I’d ask the librarian when they last needed the calendar to carry a date forward. “Every time I book next week’s rooms” gives me a reason to preserve it. If nobody can explain a surprising behavior, I record it as an open question before enshrining it in a regression test.

For the calendar, my handover note would be simple. Open next Tuesday, book a room, and find the booking on the calendar. Someone who knows the job can try that in a minute. If the booking shows up under today, we have something concrete to fix before the new screen becomes their everyday tool.
