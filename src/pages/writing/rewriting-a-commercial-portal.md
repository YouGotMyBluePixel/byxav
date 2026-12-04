---
layout: ../../layouts/Page.astro
title: What it took to rewrite a commercial portal
date: "2026-12-04"
featured: true
description: The hardest part of my Laravel rewrite was working out what people already relied on. Here’s how I’d explain that with a library booking form.
---

The hardest project I’ve worked on was rewriting a commercial portal. I was the sole developer, and the portal supported billing operations worth billions. That number gives you a sense of the responsibility. It doesn’t tell you much about the actual work of figuring out whether the rewrite was ready.

Here’s how I’d explain that part to another developer. I’ll use a made-up library booking so I can talk about the engineering and keep the client’s business private.

## Same room, same date, different job

Suppose a librarian books a room every Tuesday. I build a replacement screen, pick a room and a date, press Save, and see the booking on the calendar. I could show you both versions side by side and they’d look pretty close.

Now watch the librarian make the booking. They start from Tuesday on the calendar. The old screen carries that date into the form. My new screen opens on today’s date. In my test I picked Tuesday myself, so I covered up the difference before I even got to Save.

That’s the sort of thing I mean when I say a rewrite is hard. Somebody made a small decision years ago that saves the librarian a step every week. There may be no label, ticket, or comment explaining it. The best evidence is the way the old screen behaves when you come into it through the usual door.

## What I’d put in the handover

For that booking, I’d write down one sentence: “Open Tuesday on the calendar, choose a room, and save without re-entering the date.” Then I’d have someone open the calendar and tell me where the booking landed. If they have to ask which date to type, I’ve already learned something.

Being the person responsible for a whole portal changed what I count as finished. I want to be able to name the job someone came to do, start where they would start, and show them where their work ended up. That’s a much more useful conversation to have before a release than walking someone through a list of screens I rebuilt.
