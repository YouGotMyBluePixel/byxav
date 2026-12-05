---
layout: ../../layouts/Page.astro
title: Whose number belongs on the receipt?
date: "2026-12-04"
workPeriod: "November 2026"
description: A gift in MyDigicel taught me to give two people different roles in a test.
---

If I send you a mobile plan, the first thing I look for on the receipt is your number. I want to know that I sent it to the right person.

About 3 million customers use MyDigicel each month across 21 countries. The detail that mattered for this change was how much of the app those markets share. A purchase summary could get a phone number from the currently selected account. For an ordinary purchase, that made sense. A gift introduced a second person. Both numbers were valid, and either one looked perfectly reasonable on a receipt.

## Keep the recipient with the gift

When I choose who gets the plan, the app already has the answer the receipt needs. I changed the gifting flow to carry that number through to the summary. A purchase for my own account could keep using the selected account.

The scope of the change mattered. The summary was shared by several purchase paths. Changing the meaning of the selected account would have affected callers that had no concept of a recipient. Instead, the gift supplies one additional piece of context when it opens the summary. Existing callers can keep using the account they already selected.

There was more than one route through gifting. In one path I could use the same recipient value for the purchase request and the summary. Another path already held the recipient as part of its purchase state. Both needed to supply it when opening the receipt. Fixing the screen alone would have left the result dependent on which route the customer took.

The easiest way to miss the difference is to test with a single number. I’d sign in as one person, send the plan to another, and read the receipt as the sender. Then I’d buy a plan for myself and check that receipt too.

## Choose data that can prove you wrong

Say the selected account ends in 11 and the recipient ends in 42. For the gift, I expect 42 on the summary. For a purchase for myself, I expect 11. I’d assert the number in the recipient field specifically. Searching the whole page for 42 could pass even if the field itself showed the wrong person.

What makes this worth writing about is that the two values have the same type and are both available to the app. A type check can tell me I have a phone number. Only the purchase context tells me whose number belongs on this receipt. That’s why I carry the recipient forward from the gift instead of reconstructing it from whichever account happens to be selected later.
