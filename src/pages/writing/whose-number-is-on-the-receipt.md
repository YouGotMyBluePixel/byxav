---
layout: ../../layouts/Page.astro
title: Whose number is on the receipt?
date: "2026-12-04"
featured: true
description: A plan gift involves two phone numbers. A small change in MyDigicel taught me a better way to decide which one belongs on the confirmation screen.
---

When I send a mobile plan to someone else, I already know my own number. The number I look for on the receipt is theirs. That distinction is easy to miss when building a screen that also handles plans people buy for themselves.

I worked on this in MyDigicel. The summary screen could read a perfectly valid phone number from the account currently selected in the app. For a gift, that answered the wrong question. The person sending the plan and the person receiving it could be different, even though both numbers looked equally plausible on screen.

## Carry the detail through the action

By the time the app submits a gift, it already knows the recipient. I changed the gifting flow so it carries that number through to the summary. Other plan flows can still use the selected account. The decision belongs in the flow where we know what the person is doing.

## Give the test two different people

The test I’d choose starts with one person signed in and a different person receiving the gift. I’d check that the receipt identifies the recipient, then exercise an ordinary purchase for the signed-in account. Using the same number for both people would let either implementation pass.

That’s the lesson I took from this change. Before I test a receipt, I ask what someone would look at to decide whether the action went to the right place. Then I choose test data that makes a wrong answer obvious.
