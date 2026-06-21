---
layout: post
title: "Express Server Traffic Testing in a Distributed Environment"
category: done
lang: en
ref: request-traffic-test
---

There is a messaging module (an Express server) that sends requests to a message server.
It previously only sent requests to SKT servers, but now it needed to also send to TOAST.
A new router was created, and a full server refactoring along with traffic testing was carried out.
Processing around 2 million requests per day, so this had to be done right.

# 2023.11.21 — How to Run on Mac M2
```
brew install jmeter
open /opt/homebrew/bin/Jmeter
```
- Knowledge keeps accumulating day by day, and it feels good.
