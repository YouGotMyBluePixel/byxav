---
layout: ../../layouts/Page.astro
title: The field I leave alone
date: "2026-12-04"
description: A small browser test for a default value, and the second test that keeps it honest.
---

Imagine an order form where picking a product gives you a quantity of one. How would you test it?

My first impulse is to send an order with a product and a quantity, then check what the server saved. That’s a reasonable test of the server. But I’ve just supplied the very thing I wanted to check.

## One order, two ways

For the first order, I’d open the form, pick a product, and press Save. I’d leave the quantity field alone. Then I’d open the saved order and check the product and quantity. That catches both a blank field that blocks submission and a form that looks right but sends the wrong value.

For the second order, I’d pick the same product and change the quantity to three. A server that always saves one could pass the first test. It takes a customer changing their mind about how many they want to expose that mistake.

## Make the failure useful

There’s a third case I’d keep at the request layer. Suppose quantity is required and somebody sends an empty value. That request should produce a validation error. A blanket fallback to one would quietly turn an invalid order into a valid purchase.

## Read what actually crossed the boundary

Suppose the browser shows a faint “1” in the quantity box, Save is enabled, and the server rejects the request. There are at least two plausible explanations. The field might only have a placeholder, so its value was empty all along. Or the value might be present in the form and missing from the submitted data. Those look identical in a screenshot.

I’d inspect the input’s current value immediately after selecting the product, then compare it with the quantity in the outgoing request. If both contain one, I’d follow that request into validation. If the request contains an empty string, I can stop there and investigate how the browser assembled it. Typing one and retrying would get me past the error while destroying the evidence I came for.

There’s one more useful check after a rejected order. Correct the quantity and submit again on the same screen. I want to see that the selected product survived validation and that exactly one order was created. A form that makes people reconstruct their order after every typo has a problem even if every individual validation rule is correct.

This is where I draw the test boundary. The browser test tells me whether selecting a product supplies the promised default. A request test tells me what the server accepts if that promise breaks. Keeping both makes a failure easier to interpret. If the browser test starts failing while request validation still passes, I can investigate how the screen constructs the order before changing a business rule on the server.
