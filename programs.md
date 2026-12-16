---
layout: page
title: Programs
nav_order: 4
nav_exclude: false 
description: Description of program assignments.
has_children: true
has_toc: false
---

# Programs

You are allowed to work with one partner if you would like. Working with a
partner is not required, and partners will not be assigned. If you choose to
work with a partner, you only need to submit one copy in Canvas. The partnership
should be clearly indicated in the submission, including both partners' names.

During the Friday quiz following the deadline for each program, you will be
tested on the details of the program. Every student is responsible for knowing
everything about the program, whether they worked individually or with a partner.

{% assign assignments = site.pages | where: 'parent', 'Programs' | sort: 'nav_order' %}
{% for assignment in assignments %}
## {{ assignment.title }}

[{{ assignment.assignment_name }}]({{ assignment.url | relative_url }})

**Due:** {{ assignment.due_date | date: '%A, %B %-d, %Y' }} at 11:59 p.m.

{% endfor %}
