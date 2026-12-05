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

This is where I draw the test boundary. The browser test tells me whether selecting a product supplies the promised default. A request test tells me what the server accepts if that promise breaks. Keeping both makes a failure easier to interpret. If the browser test starts failing while request validation still passes, I can investigate how the screen constructs the order before changing a business rule on the server.
