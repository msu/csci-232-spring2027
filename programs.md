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

{% assign assignments = site.pages | where: 'parent', 'Programs' | sort: 'nav_order' %}
{% for assignment in assignments %}
## {{ assignment.title }}

[{{ assignment.assignment_name }}]({{ assignment.url | relative_url }})

**Due:** {{ assignment.due_date | date: '%A, %B %-d, %Y' }} at 11:59 p.m.

{% endfor %}
