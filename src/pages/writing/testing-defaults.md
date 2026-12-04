---
layout: ../../layouts/Page.astro
title: The first test I’d run on a migrated form
date: "2026-12-04"
description: How an order form can pass a request test and still leave a customer stuck.
---

Imagine an order form where selecting a product fills in a quantity of one. A customer buying one item can choose the product and press Save.

During a migration, it’s easy to write a request test that sends both the product ID and the quantity. That test can pass even when the new screen leaves the quantity blank. The server accepts a valid order. The customer still can’t place one using the steps they know.

## Leave the quantity alone

My first browser test would open a fresh form, select a product, and press Save without touching the quantity. Then I’d look up the saved order and check that it contains one unit of the selected product. A success banner alone can’t tell me what was saved.

## Change the default

Next I’d enter three and verify that three units were saved. Hard-coding one on the server would pass the first test while quietly discarding the customer’s choice.

Together, the tests answer two questions. What happens when a customer accepts the suggested value? What happens when they change it?
