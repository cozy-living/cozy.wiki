# Cozy - Product Requirement Documentation

## 1. Description

Cozy is a community property management system that helps residents and the property management company communicate daily issues, and improve the overall management efficiency and residents’ life quality.

## 2. Group Members

https://docs.google.com/document/d/14SYkAEqYhgZmGCQBuUPtJFO8ZnaRMjY-mLqA42ufWHU/edit

## 3. Change Log

[Change Log](https://docs.google.com/document/d/1zdTJFq294dYcr9dUOdOnD4Fx4tFR5DvIc9H20VWuZd8/edit#)

## 4. Requirement

1. Dash Board – designed to announce upcoming events, alert, monthly newsletter and condo policy;
2. Discuss Board – designed for residents to post anecdotes, concerns or whatever they want, for example like, I found the light in lower garage is out of work;
3. Chat Thread – designed for trustees to communicate instead of using email thread, the idea is coming from slack;
4. Calendar Schedule – designed to book common rooms, reserve maintenance service for the condo, such as dumpster clean, garage clean, fire alarm testing, or elevator inspection, etc.;
5. Payment Tool – designed to pay condo fee, common room reserve fee (but here we should be concerned about the data safety and privacy issue).

## 5. User Profile & Pain Points

As a common user (i.e. resident), the user faces many day-to-day problems, including room repairment orders, missing packages & mails, time conflict of common room reservation, late payment of community management fees, communication with the community management office, etc. The main features of our app address their pain points, and will therefore attract them to use our app.

As an administrator user (i.e. property management company), the user needs to manage community issues efficiently in order to satisfy the needs of all residents. However, the current way for the community management company to handle community issues manually is very inefficient. Therefore, they are in great need to switch to using our app in replacement of the manual way, in order to transit to most up-to-date digital services, and to improve management efficiency.

## 6. User Story

There are two types of users:
Resident
Administrator (Property Management Company, PMC)

As a resident:
A user can browse the dashboard (on homepage) to see the latest announcements posted by PMC (P0)
A user can create, edit and delete their post in the public discussion board, and view others and their posts. A user can reply to public posts. (P0) 
A user can follow a chat thread (private, only visible to post author and admins) (P0)
3.1 Option 1: Requirement 2 and 3 merged into one general feature
3.2 Option 2: Message system (WebSocket)
A user can book a service for a certain event type on the calendar (P0, complicated)
4.1 Option 1: 2 tabs, book common room vs others
4.2 Option 2: all types of services use the same logic - frontend shows calendar, user sees and picks from available time slot, backend grabs info and marks the time as booked
Simplified: can only book for now, may add cancel/edit order later
-> book by day, not detailed time slot
-> 2 options (day, service) (pass to backend: which user, which day, which service)
-> do not consider time conflict for now
-> hardcode type of services
4.3 Users should be able to see their past reservations (status: under review/approved/…) (P1, not necessary)
A user can make payments to PMC (P0)
5.1 user profile page (P1)
5.2 display monthly statement (i.e. money user needs to pay to PMC) on user profile page (PMC can optionally modify the amount of monthly payment)
-> only display a number (book a service: number += x)
5.3 real payment (i.e. Stripe API) (P2)

As an administrator:
An administrator can publish upcoming events on the dashboard. (P0)
For Option 1 in Feature 2, an administrator can reply to a resident’s post (both public and private posts). (P0)
An administrator can view the scheduled services requested by residents. (P0)
3.1 (can be in user profile) view all requests, and should be able to modify a resident’s request status (status: under review/approved/…) (P1, at least can see the request, completed: deleted)
3.2 should be able to upload and modify available time slots for different services- facilities - we can hardcode it, provide available room No. (201, 202, 203) (P1)

## 7. Features

[Feature List](https://docs.google.com/document/d/1zdTJFq294dYcr9dUOdOnD4Fx4tFR5DvIc9H20VWuZd8/edit#)

## 8. User Journey

UI & Frontend Component Discussion (1/30): 
1.Logo
2.HomePage (dashboards, customized navbar buttons for admin/resident),
admin: Posts, CreateAnnouncement, ViewService (CreateService)
resident: Posts (filter, create, edit, delete post, reply a post),Payment
3.Service (ReserveService, ViewAllPastReservations)
4.DiscussBoard (posts + chat threads), 
5.Signup, Login,
6.Confirmation Window Popup,
7.MakePayment Window Popup

UI Prototypes:
https://miro.com/app/board/uXjVOP9PE1Y=/

Frontend Component Tree Diagram:
https://app.diagrams.net/?state=%7B%22ids%22:%5B%221xwWjgsVeIYMNcwyrG9zCda7pYdbh-ZfB%22%5D,%22action%22:%22open%22,%22resourceKeys%22:%7B%7D%7D

API Documentation:
https://docs.google.com/document/d/1LLQX0z0ZPF6sfsjUweT3RumIj0ZczjyTNE3MAvJYzzs/edit

DB Entity Relationship Diagram:
https://app.diagrams.net/#G1cGTd0oRyGkhQOIIeLI4RYASQOdp0Cfl6


## 9. Proposed Tech Stack

1.Frontend: React.js, Ant Design
2.Backend: Spring Boot
3.Database: MySQL
4.Deployment: Frontend and backend deployed separately on AWS

## 10. Prospect

P2 features to be considered after implementing all P0 and P1 features:
1. Product-level:
Payment - e.g. integrate with Stripe APIs for real payment
Search by user/post/etc.
2. Technically:
Pagination/Infinite roll
Realtime in-app notification (e.g. order being processed, order complete)