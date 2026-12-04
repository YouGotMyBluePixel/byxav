---
layout: ../../layouts/Page.astro
title: The second tap on Attach
date: "2026-12-04"
description: A cancelled file picker in a Flutter chat integration taught me where to look when an SDK works once.
---

Open a support chat, tap Attach, then change your mind and close the file picker. A moment later you find the photo you wanted. Can you tap Attach again?

I worked on that exact case in a Flutter integration for Ada chat. Cancelling the picker could leave the attachment button unusable. A test that uploaded a file on its first attempt would have missed the problem entirely.

## Follow the interaction across the boundary

To someone using the app, attaching a file is one action. In the implementation, the chat asks for an attachment, the operating system opens a picker, and control eventually returns to the chat. Selecting a file and dismissing the picker are both ordinary ways to finish that interaction. Only one of them produces a file.

When I trace a problem like this, I want to know which part still thinks the first request is in progress. Can the chat ask again? Does the native picker open again? Can the next selection make it all the way back? The first step that fails tells me where to look next.

## Test the next thing the person does

For a regression check, I’d cancel once, attach a file on the second attempt, and verify that it appears in the conversation exactly once. Just checking that the picker closed leaves the important question unanswered: did the person get a working chat back?

I like this check because it takes a few seconds and exercises a path I can easily miss when I already know which file I’m going to pick.
