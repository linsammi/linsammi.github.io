---
layout: essay
type: essay
title: "Final Project Idea"
date: 2026-11-05
labels:
  - Software Engineering
  - Nextjs
---

# Final Project Idea: UH Lost & Found

## Overview

### The Problem

It's relatively easy to lose things while walking around campus, even when you're being careful. However, once you realize something is missing, it can be difficult to retrace your steps and figure out where you lost it.

Going to a lost-and-found office isn't always helpful because there is no guarantee that someone has turned in your item. There are also multiple lost-and-found locations around campus, making it even harder to know where to look. Students may also post lost items on social media, but those posts can easily go unnoticed.

### The Solution

Our idea is to create a UH Lost & Found website where students can easily post and search for lost or found items around campus. Users will be able to upload pictures, provide descriptions, and include the location where an item was lost or found. Students can also browse and filter posts by category, location, and date to find possible matches.

Students will be able to create accounts using their UH email addresses to post items, manage their listings, and submit claims. The website will also suggest possible matches between lost and found items to make searching easier.

When someone finds an item, they can either hold onto it temporarily or turn it in to a campus lost-and-found location, such as Campus Center. Our website will help connect the person who lost an item with the person who found it, making it easier to arrange a safe return.

Overall, our goal is to create a convenient and organized way for UH Mānoa students to recover their belongings.

## Names of Proposers

- Riki Sanehira
- Sammie Lin
- Ethan Kirkham
- Jeremy Molina

This project idea was collaboratively developed by the group members listed above.

## Mockup Page Ideas

1. **Home Page**
   - Introduces the website and its purpose.
   - Displays recently lost and found items.
   - Provides quick access to searching or reporting items.

2. **Login/Register Page**
   - Allows students to register and log in using their UH email addresses.
   - Provides access to posting items, managing listings, and submitting claims.

3. **Browse Items Page**
   - Displays reported lost and found items.
   - Shows pictures, descriptions, categories, and locations.
   - Allows students to view more information about an item.

4. **Post an Item Page**
   - Allows students to report lost or found items.
   - Users can upload pictures, add descriptions, select categories, and provide locations and dates.
   - Users can indicate whether they are holding onto a found item or have turned it in to a lost-and-found location.

5. **Search Page**
   - Allows students to search for specific items.
   - Provides filters by category, location, date, and lost/found status.
   - Displays suggested matches between lost and found posts.

6. **My Posts Page**
   - Allows students to view and manage their posts.
   - Users can edit descriptions, update information, or mark items as returned.
   - Displays suggested matches and the status of submitted claims.

7. **Claim Item Page**
   - Allows students to submit ownership claims for found items.
   - Includes private verification questions created by the finder.
   - Allows the finder to approve or reject a claim.
   - Displays claim status and pickup information after approval.

8. **Admin Page**
   - Allows administrators to review reported items and claims.
   - Provides tools to remove spam, inappropriate posts, or fraudulent claims.
   - Helps maintain a safe and reliable platform.

## Use Case Ideas

1. Users register and log in with a UH email.
2. Users post a lost or found item with a description, category, location, date, and photo.
3. Users see suggested matches between their lost posts and found items.
4. Users claim a found item by answering the finder's verification question, and the finder approves or rejects the claim.
5. Admins moderate posts and remove spam or fake claims.

## Beyond the Basics

We plan to use Next.js, React, Bootstrap 5, and GitHub to develop our website. The website will include user authentication through UH email registration and a database to store lost-and-found posts, user information, and claims.

One of our special features will be a **secure ownership verification and pickup system**. When someone finds an item, they can create a private verification question based on details that only the actual owner would likely know, such as unique markings, stickers, or the contents of a bag. These details will not be publicly displayed.

When someone submits a claim, they will answer the verification question. The person holding the item can review the answer and approve or reject the claim. Once a claim is approved, the website will generate a short, unique, one-time security PIN that can be used to confirm the pickup. After the code is verified and the item is returned, the post will be marked as returned.

If an item has been turned in to Campus Center or another campus lost-and-found location, we hope to eventually coordinate with staff so the same pickup verification system could be used there.

Another feature we would like to implement is **suggested item matching**. The website could compare lost and found posts based on their categories, descriptions, locations, and dates. If two posts appear similar, the system could suggest a possible match to help students find their belongings more quickly.

We also plan to include **admin moderation tools** to help prevent spam and fraudulent claims. Administrators would be able to review reported posts and remove suspicious or inappropriate content.

If time allows, we would also like to add notifications when a possible matching item is posted or when the status of a claim changes.

Overall, we believe UH Lost & Found would be a useful resource for the UH Mānoa community. By combining organized searching, suggested matches, and a secure claiming system, we hope to make finding and returning lost belongings easier and safer for everyone.
