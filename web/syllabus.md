---
title:      Syllabus
layout:     main
---

## Logistics

CS 5220 / CS 4230, {{ site.data.logistics.semester }}: Applied High-Performance and Parallel Computing

Lecture Time: {{ site.data.logistics.time }}  
Lecture Location: {{ site.data.logistics.location }}  
Credits: {{ site.data.logistics.credits }}

{% assign prof = site.data.logistics.prof -%}
Prof: [{{ prof.name }}]({{ prof.url }})  
E-mail: <{{ prof.email }}>  
{% if prof.office %}Office: {{ prof.office }}  {% endif %}
Office hours: 
{% for oh in prof.oh -%}
  {%- if oh.url -%}
    [{{ oh.when }}]({{ oh.url }})
  {%- else -%}
    {{ oh.when }}
  {%- endif -%}
  {%- if oh.where -%}, {{ oh.where }}{%- endif -%}
  {%- unless forloop.last %}; {%endunless %}
{% endfor %}

{% for ta in site.data.logistics.staff %}
{{ ta.role | default: "TA" }}: {% if ta.url %}[{{ ta.name }}]({{ ta.url }}){% else %}{{ ta.name }}{% endif %}  
{% if ta.email %}Email: <{{ ta.email }}>  
{% endif %}{% if ta.oh %}Office hours: 
{% for oh in ta.oh -%}
  {%- if oh.url -%}
    [{{ oh.when }}]({{ oh.url }})
  {%- else -%}
    {{ oh.when }}
  {%- endif -%}
  {%- if oh.where -%}, {{ oh.where }}{%- endif -%}
  {%- unless forloop.last %}; {%endunless %}
{% endfor %}{% endif %}

{% endfor %}

CS 5220 co-meets with CS 4230. The two courses share all lectures, readings, and course infrastructure, and differ only in the required graded work described below. Credit cannot be received for both CS 4230 and CS 5220.

### A Warm Welcome to CS 5220 / CS 4230!

I'm excited to kick off another semester of this class, and the first one in which CS 5220 co-meets with the new undergraduate course CS 4230!

The first two weeks of lectures provide the foundation for the course, covering performance basics and an overview of computer architecture and memory hierarchy. If you are not yet enrolled but plan to be, you are welcome to attend as long as seating is available.

Late enrollment after the first three weeks may be possible, but please note that deadlines, late penalties, and slip days are **not** affected by late enrollment.

Please read the syllabus carefully to familiarize yourself with course policies and expectations. If you have any questions, feel free to post on Ed Discussion, either publicly or privately. I look forward to a great semester and seeing all of you in class!

## Course Description

**Please note that the syllabus will continue to be updated until the beginning of the classes.**

CS 5220 / CS 4230 is an introduction to performance tuning and parallelization, particularly for scientific and data-intensive codes. Topics include:

- Single-processor architecture, caches, and serial performance tuning
- Performance modeling and analysis: arithmetic intensity, the Roofline model, strong and weak scaling, Amdahl and Gustafson
- Basics of parallel machine organization
- Shared-memory programming with OpenMP
- Distributed-memory programming with MPI
- Single-GPU programming with CUDA
- Multi-GPU programming with NVSHMEM
- Programming emerging accelerators: Cerebras CS-3 (simulator) with CSL
- Parallel patterns: data partitioning, synchronization, and load balancing
- Parallel numerical algorithms
- Parallel graph algorithms
- Parallel algorithms in science and engineering

You should be able to read and write serial programs in C++ or a related language and should be familiar with computer architecture at the level of CS 3410. Because examples are drawn primarily from engineering and scientific computation, some prior exposure to numerical methods is useful but not required.

Prior exposure to parallel programming is not required, and students from fields involving simulation and data-intensive applications are particularly welcome!

### Prerequisites

CS 3410 or equivalent background in computer architecture; ability to read and write serial programs in C or C++.

### Learning Outcomes

By the end of the course, students will be able to:

- Analyze the performance of a serial or parallel program by measuring runtime, identifying bottlenecks, and relating observed behavior to the underlying architecture and memory hierarchy.
- Apply performance models, including the Roofline model and strong and weak scaling analysis, to predict achievable performance and to determine whether a kernel is compute-bound or memory-bound.
- Implement parallel solutions to scientific and data-intensive problems using distributed-memory, single-GPU, and multi-GPU programming models.
- Evaluate design trade-offs in data partitioning, synchronization, and load balancing, and justify an implementation choice using empirical scaling results.
- In CS 5220, students **additionally** complete HW5, programming emerging accelerators: Cerebras CS-3 (simulator) with CSL.

## Course Structure and Requirements

The course meets twice weekly for 75 minutes. Attendance is not mandatory but is strongly encouraged; slides are posted before class and updated afterward as needed. There is no textbook.

<!-- Hidden for now (Programming Assignments, In-Class Quizzes, Final Project).
     Remove this comment wrapper to show the three sections again.

### Programming Assignments

Five programming assignments are released over the course of the semester. Each requires students to parallelize and tune real code, run performance experiments on NERSC Perlmutter or the Delta system at NCSA, and write a short report analyzing the results.

- **HW1**: Serial performance tuning and performance modeling: profiling, cache blocking, and vectorization of a dense kernel, with a Roofline analysis of the tuned code.
- **HW2**: Distributed-memory parallelism with MPI.
- **HW3**: Single-GPU programming with CUDA.
- **HW4**: Multi-GPU programming with NVSHMEM.
- **HW5**: Emerging accelerators: Cerebras CS-3 (simulator) programming with CSL.

Every assignment report includes a performance-analysis component: students are expected to state the expected bottleneck, support it with a model such as Roofline or a scaling argument, and compare that expectation against the measured results. Each assignment is released on a Thursday and is due two weeks later on a Thursday, with a check-in submission after the first week required for full credit. Each assignment is expected to require substantially more than one day of work; students are strongly discouraged from beginning the day before the deadline. Assignments are completed individually (see Collaboration below).

- **CS 5220 requirement:** students enrolled in CS 5220 must complete all five programming assignments. All five count toward the final grade.
- **CS 4230 requirement:** students enrolled in CS 4230 must complete four of the five programming assignments. HW5 is not required for CS 4230 and does not count toward the CS 4230 final grade. Any student who wishes to attempt it is welcome to do so.

### In-Class Quizzes

In-class quizzes are short and on paper, and are announced on the course website at least 1 week ahead of time: **6 for CS 5220 and 4 for CS 4230**. Each quiz is closed-book, takes roughly 15-20 minutes, and covers material from the preceding lectures. Quizzes are the mechanism by which lecture material that has no associated programming assignment is assessed.

Quizzes are graded. There are no makeup quizzes.

Quizzes are common to CS 5220 and CS 4230. Questions are identical, and the two courses are graded separately.

### Final Project

In place of a final examination, all students complete a semester-long final project on a topic of their choosing. The instructor will suggest projects, and students may also propose their own. Group projects are encouraged.

Project milestones:

- Project proposal, due before spring break.
- Project presentation during the final two lectures of the semester.
- Final project report, due during the final examination period.

Every project must include an implementation, a performance evaluation on Perlmutter, Delta, or comparable hardware, and a written report describing the design and the measured results.

The final project requirements are identical for CS 4230 and CS 5220. Projects are proposed, carried out, and graded to the same standard in both courses, and students from the two courses may form joint project groups.

-->

### Course Technology

This spring, we will distribute code via Git repositories and recommend using Git for code development and submissions, though this is not strictly required.  The assignment submissions and grading will generally be managed through Canvas. For discussion, we will use Ed Discussion which you can also access through the course Canvas site.

## Course Policies

### Grading

Grading details will be posted before the start of classes.

There is no final examination. The final project report is due during the final examination period, and project presentations are held during the final two lectures of the semester.

### Slip Days and Late Policy

You may use up to **6 slip days total**, with **at most 2 per assignment**.  

A submission late by even **1 second counts as 1 late day**.  

For each late day, either one slip day is used or a **1.5% late penalty** is applied if no slip days are available or if the submission is more than 2 days late.

You cannot turn in work **more than 7 days late**; doing so will result in a **0** on the assignment.

### Exception (Strict Deadlines)

The late policy and slip days **do not apply** to **in-class quizzes**, the **Final Project Presentation**, or the **Final Project Report**. Deadlines for these are **strict**. 

### Extension Policy

You will have two weeks to complete each coding assignment and more than a month to complete the final project. **NO extensions will be granted** for reasons such as midterms, conference or journal paper deadlines, conference travel, similar professional obligations, or minor illness. You should plan accordingly and use slip days when necessary. Emails requesting extensions for these or similar reasons will be ignored.

If you need additional accommodation, you must request it in writing and in advance, including a clear rationale and a concrete plan for when you will be able to submit the work. Granting additional accommodation is not guaranteed.

### Devices in Class

The use of smartphones, laptops, and other electronic devices (e.g., tablet) is **not** permitted during class. Research shows that these devices can hinder learning and slow the pace of instruction for both the user and those around them. I recommend taking notes with paper and pen or printing the lecture slides in advance and annotating them during class.

### Collaboration

An assignment is an academic document, like a journal article.
By turning it in, you are claiming everything in it is your
original work, *unless you cite a source for it*.

You are welcome to discuss homework and projects among yourselves in
general terms. However, you should not look at code or writeups from
other students, or allow other students to see your code or writeup,
even if the general solution was worked out together. Unless we
explicitly allow it on an assignment, we will not credit code or
writeups that are shared between students (or teams, in the case of
projects).

If you get an idea from a classmate, the TA, a book or other published
source, or elsewhere, please provide an appropriate citation. This is
not only critical to maintaining academic integrity, but it is also an
important way for you to give credit to those who have helped you out.
If in doubt, cite! Code or writeups with appropriate citations will
never be considered a violation of academic integrity in this class
(though you will not receive credit for code or writeups that were
shared when you should have done them yourself).

### Use of Generative AI

<!-- You may use generative AI tools if you wish, but we ask that **you
explicitly state where and how you have used these tools**. If you do
use generative AI, you should make sure that you understand the
generated code or text. You are ultimately the responsible party for
your submissions, and incorrect or nonsensical results will be graded
the same whether they are produced by a human or an AI system. -->

Generative AI tools (e.g., ChatGPT, GitHub Copilot) may be used **selectively and transparently**, subject to the following rules:

**Disclosure and Responsibility:**

- If you use generative AI in any form, you must explicitly state **where** and **how** it was used.
- You must fully understand any AI-generated content you rely on.
- You are ultimately responsible for everything you submit; incorrect or nonsensical results will be graded the same whether produced by a human or an AI system.

**Writing and Report:**

- Generative AI is **strictly prohibited** for:
  - Assignment reports
  - Project reports
  - Written explanations, analyses, or conclusions
- All written content must be entirely your own.

**Code:**

- For coding assignments and the coding portion of the final project, GenAI may be treated as a *collaborator* (see Collaboration Policy).
- You may **not** copy code verbatim from:
  - Generative AI tools
  - Other students or groups
  - The web
- Any code you submit must be written, understood, and adapted by you.

**Recommended Heuristics:**

- Do not copy AI-generated text or code directly into your assignment.
- Do not have your assignment and an AI assistant open at the same time.
- Use AI tools only for high-level guidance, brainstorming, or debugging assistance—not as a source of final content.

**Academic Integrity:**

- Plagiarism or misrepresentation of authorship is a violation of the Academic Integrity Policy.
- Proper disclosure and citation are required for any ideas or guidance obtained from AI tool(s) in the assignment or final report.

### Course Clusters: Perlmutter and Delta

The machines on which assignment performance is graded are **NERSC Perlmutter** and the **Delta system at NCSA**; the assignment handout states which machine to use. Use of these systems is **strictly limited to work for this course**. Any use for other courses, personal projects, or unrelated research constitutes a **violation of the Cornell Academic Integrity Policy** and will be addressed accordingly.

Be aware that Perlmutter may be unavailable for **24–48 hours every 2–3 weeks** due to planned maintenance. You must plan accordingly and **not wait until the last minute** to start your homework. **NO extensions will be granted for planned outages.** You are expected to regularly check the machine status and outage schedule (see link on the course site).

For **unplanned outages**, the course staff will consider extensions based on  
(a) **when** the outage occurs and  
(b) **how long** it lasts.

For example:
- If an unplanned outage occurs within **3 days of the homework release** and lasts **less than 48 hours**, **no extension** will be granted.  
- If an unplanned outage occurs within **3 days of the homework due date**, an extension will be granted **proportional to the outage duration** (e.g., a 1-day extension for a 1-day outage).

The course staff receives outage notifications directly from NERSC. Therefore, **do not email the staff about unplanned outages**. The staff is already aware of them and will communicate any decisions regarding extensions as soon as possible. Please be patient.


### Accommodations for Students with Disabilities

Your access to this course is important. Please request your accommodation letter early in the semester, or as soon as you become registered with SDS, so that we have adequate time to arrange your approved academic accommodations.

### Inclusivity Statement

Cornell University (as an institution) and I (as a human being and instructor of this course) are committed to full inclusion in education for all persons. Reasonable accommodations and services are available to individuals with temporary or permanent disabilities, to students with DACA or undocumented status, to students facing mental health or other personal challenges, and to students with other kinds of learning challenges. Please feel free to let me know if there are circumstances affecting your ability to participate fully in this course.

Helpful resources include:

- **Office of Student Disability Services:** https://sds.cornell.edu  
- **Cornell Health CAPS (Counseling & Psychological Services):** https://health.cornell.edu/services/counseling-psychiatry  
- **Undocumented/DACA Student Support:** See the list of campus resources at  
  https://dos.cornell.edu/undocumented-daca-support/undergraduate-admissions-financial-aid


### Academic Integrity

Everyone is expected to uphold academic integrity. Coursework is stressful,
and you may feel pressure from it or from other factors,
but that is no reason for dishonesty!  If you feel you can't complete
the work on the own, come talk to the professor, the TA, or your advisor,
and we can help you figure out what to do.

For more information, see Cornell's [Code of Academic Integrity][coai].

### Emergency Procedures

In the event of a major campus emergency, course requirements, deadlines, and
grading percentages are subject to changes that may be necessitated by a
revised semester calendar or other circumstances. Any such announcements will
be posted to Ed Discussion and [the course home page](index.html).

[coai]: https://deanoffaculty.cornell.edu/faculty-and-academic-affairs/academic-integrity/code-of-academic-integrity/
