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

When I first started programming, my main goal was to get my code to work. I did not spend much time thinking about how it was organized, how easily it could be modified, or whether someone else would understand it. However, as I gained more experience developing software with other people, I started to care more about the structure and quality of my code.

Design patterns are reusable approaches to common problems in software development. I like to think of them as blueprints for building software. Rather than solving the same problem from scratch every time, developers can use established approaches and adapt them to their specific needs.

These patterns can make software easier to understand, maintain, and expand as a project grows.

## Finding Patterns in My Own Code

While developing UH Lost & Found, a web application that helps university students recover lost belongings, I realized how useful it was to reuse existing code. One design approach we used was component-based architecture. React allows developers to break an application into smaller, reusable components instead of recreating the same elements repeatedly.

For example, on our Browse Items page, we display multiple lost and found items using a consistent card layout. Although each item has a different image, name, and description, the overall structure remains the same.

<img class="img-fluid rounded" src="../img/design-patterns.png" alt="UH Lost and Found Browse Items page showing consistent item card layouts">

*Our Browse Items page demonstrates how a consistent layout can display different items without recreating the design for each one.*

Using reusable components also makes future changes easier. Instead of individually modifying every card, developers can update a shared component and have those changes reflected across multiple listings. This reduces repetitive code and helps maintain visual consistency throughout the application.

Our application also incorporates some principles associated with the Model-View-Controller (MVC) pattern. Prisma handles interactions with our database models, React components present information to users, and application logic processes data and user actions.

Although Next.js does not strictly follow traditional MVC architecture, separating these responsibilities helps keep the application organized. It also makes it easier to identify which part of the application needs attention when something goes wrong.

## Learning the Hard Way

One of the more frustrating parts of working on a team project was learning how to share code without interfering with each other's work. At one point, I accidentally made changes that affected our main code and broke part of the application. Going back and fixing everything was not fun.

This experience helped me understand why having an organized codebase is important. When code follows a consistent structure, I have a better idea of what to expect, where to look for problems, and what each component is responsible for.

Design patterns cannot prevent every programming mistake, but they can make a system easier to understand and troubleshoot. Combined with version control, testing, and communication, an organized architecture can make collaborative development much more manageable.

## Beyond Web Development

As a computer engineering student, I find these ideas relevant beyond web applications. In robotics and embedded systems, separating responsibilities can make complex systems easier to develop and maintain.

For example, a robot may have separate modules responsible for reading sensors, controlling motors, and making navigation decisions. Organizing these responsibilities allows engineers to modify or test individual parts of the system without unnecessarily changing everything else.

The technologies may be different, but the underlying goal remains the same: creating systems that are organized, understandable, and adaptable.

## Preparing for the Real World

Learning about design patterns has changed how I evaluate my own code. Instead of only asking whether something works, I now consider how easily it can be reused, modified, and understood by another developer.

Not every problem requires a complicated design pattern. Sometimes, a simple solution is the most effective approach. The important skill is recognizing when an established design approach can improve the quality of a system without introducing unnecessary complexity.

As I continue my engineering career, I hope to apply these principles when developing reliable systems that other engineers can understand, maintain, and improve.

## AI Acknowledgment

I used ChatGPT to help organize my thoughts and revise the structure and wording of this essay. The experiences and opinions discussed are my own.

