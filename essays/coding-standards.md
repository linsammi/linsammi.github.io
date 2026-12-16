---
layout: essay
type: essay
title: "Why Is ESLint Yelling at Me?"
date: 2026-09-24
published: true
labels:
  - Software Engineering
  - Coding Standards
  - ESLint
---

## More Than Just Formatting

When I first started programming, I thought coding standards were mostly about keeping code organized and making it look nice. I never really considered how they could help me become a better programmer. After using ESLint with TypeScript, I began to understand that coding standards are useful for more than just formatting. They help make code more consistent, readable, and easier to maintain, especially when working on larger projects.

## Getting Used to ESLint

My first experience with ESLint was both helpful and a little annoying. Sometimes I thought my code was finished, but ESLint still found something that needed to be fixed. Since I was more familiar with Python, adjusting to TypeScript's syntax and coding conventions took some practice.

One example was when I worked on a TypeScript program involving cities in Hawaii. ESLint identified several formatting issues in my code, including using double quotes instead of single quotes and missing a trailing comma.

Initially, I was frustrated because my program still worked despite these formatting differences. However, I realized that coding standards are not always about whether a program runs correctly. They are also about making sure the code follows a consistent structure.

For example, a simple piece of TypeScript code might look like this:

```typescript
const cities = [
  "Honolulu",
  "Hilo",
  "Kailua"
];
```

Depending on the ESLint configuration, the code might need to be changed to follow rules for single quotes and trailing commas:

```typescript
const cities = [
  'Honolulu',
  'Hilo',
  'Kailua',
];
```

Both versions accomplish the same thing, but the second follows the coding conventions configured for the project.

I also learned that ESLint has a `--fix` option that can automatically correct many formatting problems. This makes the process much more manageable and allows developers to spend less time fixing repetitive styling issues.

## Why Coding Standards Matter

Coding standards become especially important when working with other people. Code should not only work; it should also be easy for someone else to read and understand.

If every programmer uses a different style, it becomes harder to review and modify code. Following shared standards makes the codebase more predictable and allows developers to focus on understanding the actual logic instead of adjusting to different programming styles.

This became more relevant to me while working on UH Lost & Found, a web application developed collaboratively with other students. When multiple developers contribute to the same application, maintaining consistency helps everyone navigate and understand the shared codebase.

Another thing I learned is that ESLint and TypeScript serve different purposes. TypeScript can identify type-related problems, while ESLint checks code against configured rules that can address style, potential bugs, and programming conventions.

Using both tools gives me more confidence in my work. Instead of assuming everything is correct because my program runs, I can use these tools to identify issues I might have overlooked. Although they cannot replace testing, they provide an additional layer of quality control.

## Building Better Programming Habits

Moving forward, I want to make checking coding standards part of my regular development process rather than something I only do after finishing a program.

Running ESLint more frequently helps catch small issues earlier instead of dealing with a long list of errors at the end. Automated checks can also be incorporated into a team's development workflow to identify problems before changes are merged into a shared codebase.

As a computer engineering student, I believe these habits are valuable beyond web development. Whether developing embedded software, robotics applications, or larger engineering systems, writing understandable and consistent code makes future maintenance and collaboration easier.

## Final Thoughts

I still do not love fixing every ESLint error, but I appreciate how it has helped me improve my coding habits. It makes me pay more attention to how I write code instead of only caring about whether it runs.

Writing good software involves more than making a program functional. It also means writing code that other people can understand, maintain, and improve.

Sometimes, ESLint yelling at me is exactly what I need to become a better developer.

---

*AI Use Disclosure: I used ChatGPT to help organize my thoughts and revise the wording of this essay. The experiences and opinions discussed are my own.*

