---
layout: page
title: Course Info
nav_order: 0
permalink: /:path/
---

# Energy Markets and Data Analytics

<img class="course-icons" src="{{ '/assets/images/ropes_icons.svg' | relative_url }}" alt="Icons for energy systems, data, and markets and analytics">


This course is supported by the **[Rutgers Climate and Energy Institute](https://rcei.rutgers.edu)** and part of the [RCEI Clean Energy Graduate Certificate Program](https://rcei.rutgers.edu/about/programs/clean-energy-fellowship-certificate/clean-energy-certificate/).


## Course information

- **Course:** 16:540:559:01/90/91 – Energy Markets and Data Analytics
- **Semester:** Spring 2027
- **Meetings:** Mondays, 6–9 pm, COR 602
- **Delivery format:** In-person, hybrid, or online (to be confirmed)
- **Instructors:** Prof. Robert Mieth ([robert.mieth@rutgers.edu](mailto:robert.mieth@rutgers.edu)), Daniel Moore ([dm1317@scarletmail.rutgers.edu](mailto:dm1317@scarletmail.rutgers.edu))
- **Office hours:** To be announced
- **Course platforms:** Canvas
- **Prerequisites:** Basic knowledge of optimization and mathematical programming (see [below](#prerequisites))

{: .note }
The exact format of the course (online, in-person, or hybrid) will be determined shortly before or after the start of the semester, depending on the number of registrations. If you can attend in person, we strongly encourage you to register for section 01.

## Description

Power and energy systems are the backbone of modern society. Their planning and operation require complex decision-making processes to ensure the reliability and affordability of electric power supply. This course provides students with the fundamental tools from mathematical modeling, data science, and energy economics to understand and contribute to today's challenges in energy system planning and markets.

The material is covered through a series of lectures accompanied by interactive, hands-on workshop sessions that introduce state-of-the-art open-source computational tools.

## Learning goals

The course is organized around three modules that reflect the typical approach to planning and modeling electric energy systems. See the [schedule]({{ site.baseurl }}/schedule/) for details.

- **Module I – Resource adequacy and capacity markets.** Students will gain an understanding of the criteria and quantitative approaches used to plan energy systems, specifically the bulk power system. We introduce capacity credits, capacity markets, reliability metrics, and probabilistic Monte Carlo reliability assessment. Students will set up and run their own resource adequacy model on a test system.
- **Module II – Capacity planning and energy economics.** Students will learn the fundamental economics of energy system investment planning (e.g., CAPEX, OPEX, fixed and variable cost, net present value, LCOE) and derive quantitative methods to plan an optimal technology portfolio. Students will perform clustering analysis to identify representative planning days and set up their own capacity planning optimization model.
- **Module III – Production cost and electricity market modeling.** Students will learn about least-cost dispatch and electricity market clearing. We investigate cost drivers and operational security requirements and discuss marginal and locational marginal prices using linearized power flow models. Students will implement a multi-period production cost model from which electricity prices can be derived.

## Course structure

- **Lectures** introduce the concepts and models of each module.
- **Guided workshops** are interactive, hands-on sessions in which we implement the methods from the lectures together.
- **Independent workshops** give time to work on the models and the course project with access to the instructors, and include the module quiz.
- **Course project:** A project developed throughout the semester using provided tasks, data, and supporting materials. Students work individually or in small groups, depending on enrollment. Project organization will be communicated at the beginning of the course.

### Prerequisites

There are no formal prerequisites, but students are expected to have basic knowledge of optimization and mathematical programming, e.g., at the level of *Deterministic Models in OR* (14:540:311) or equivalent. Prior programming experience is useful. We will provide self-study materials for students who wish to refresh the needed preliminaries.

### Course materials and software

Lecture and workshop materials, data, supporting materials, and assignments will be provided through this website and/or Canvas. The workshops use [Julia](https://julialang.org) and [JuMP](https://jump.dev) as the central programming tools. No prior knowledge of either is required. Other programming languages or optimization environments may be used after consultation with the instructors.

## Quick links

- [Schedule]({{ site.baseurl }}/schedule/)
- [Course Staff]({{ site.baseurl }}/staff/)