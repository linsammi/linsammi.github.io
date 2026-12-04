---
layout: essay
type: essay
title: "Building Software That Doesn't Fall Apart"
date: 2026-12-03
published: true
labels:
  - Software Engineering
  - Design Patterns
  - React
---

## More Than Just Getting Code to Work

Before taking ICS 314, my main goal when coding was to get things to work and meet the minimum requirements. I did not spend much time thinking about how my code was organized or how someone else would understand it. However, as I gained more experience with software engineering, I started to care more about the structure and quality of my code.

Design patterns are reusable solutions to common problems in software development. I like to think of them as blueprints for building software. Instead of figuring out how to solve the same problem every time, developers can follow an established approach. This makes code easier to understand, maintain, and reuse.

## Finding Patterns in My Own Code

While developing our UH Lost & Found application, I realized how useful it was to reuse existing code. One design approach we used was component-based design. React allows us to break our application into smaller, reusable components instead of writing everything from scratch.

For example, on our Browse Items page, we display multiple lost and found items using a consistent card layout. Although each item has a different image, name, and description, the overall structure remains the same. Recognizing these similarities made development easier and helped me identify patterns in my own code.

<img class="img-fluid" src="../img/design-patterns.png" alt="UH Lost and Found Browse Items page showing consistent item card layouts">

*Our Browse Items page demonstrates how a consistent layout can display different items without recreating the design for each one.*

Our application also follows some principles of the Model-View-Controller (MVC) pattern. Prisma manages our database models, React components display information to users, and application logic handles how information is processed. While Next.js does not strictly follow traditional MVC, this separation helps organize different responsibilities within our application.

## Learning the Hard Way

One of the most frustrating parts of working on a team project was learning how to share code without interfering with each other's work. At one point, I accidentally made changes that affected our main code and broke part of the application. Going back and fixing everything was not fun.

This experience helped me understand why having an organized codebase is important. When code follows a consistent structure, I have a better idea of what to expect, where to look for problems, and what each component is responsible for.

## Preparing for the Real World

Throughout this semester, I have become more confident in my ability to build useful applications. Receiving feedback from my classmates and others also helped me understand what users actually want, rather than only focusing on whether my code works.

Learning about design patterns has shown me that software engineering is not just about completing an assignment. It is also about creating something that other people can use, understand, and improve. I believe this experience has given me a good foundation for what is to come in my engineering career.

## AI Acknowledgment

I used ChatGPT to organize my thoughts. The experiences and opinions discussed in this essay are my own.
