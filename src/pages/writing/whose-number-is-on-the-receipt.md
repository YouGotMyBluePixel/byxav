---
layout: ../../layouts/Page.astro
title: Whose number is on the receipt?
date: "2026-12-04"
description: A plan gift involves two phone numbers. Which one would you look for after sending a gift?
---

When I send a mobile plan to someone else, I already know my own number. The number I look for on the receipt is theirs. That distinction is easy to miss when building a screen that also handles plans people buy for themselves.

I worked on this in MyDigicel. The summary screen could read a perfectly valid phone number from the account currently selected in the app. For a gift, that answered the wrong question. The person sending the plan and the person receiving it could be different, even though both numbers looked equally plausible on screen.

## Carry the detail through the action

By the time the app submits a gift, it already knows the recipient. I changed the gifting flow so it carries that number through to the summary. Other plan flows can still use the selected account. If I’m sending you a gift, the number on my receipt now comes from the same choice I made when I picked you.

## Give the test two different people

The test I’d choose starts with one person signed in and a different person receiving the gift. I’d check that the receipt identifies the recipient, then exercise an ordinary purchase for the signed-in account. Using the same number for both people would let either implementation pass.

If I only had one test account handy, I’d make a point of setting up a second one for this. Seeing my own number on both screens is exactly how I could miss the problem.
