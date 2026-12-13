---
layout: default
---

# Study Spottah

## Github Actions: Continuous Integration w/Playwright Tests

[![CI](https://github.com/Consonant-Soup/Study-spottah/actions/workflows/ci.yml/badge.svg)](https://github.com/Consonant-Soup/Study-spottah/actions/workflows/ci.yml)

## Table of contents

* [Overview](#overview)
* [Link to Github Organization and repositories](#link-to-github-organization-and-repositories)
* [Team Contract](#team-contract)
* [Deployment](#deployment)
* [User Guide](#user-guide)
* [Community Feedback](#community-feedback)
* [Development History](#development-history)
* [Example enhancements](#example-enhancements)
* [Team](#team)
* [Study Spottah Effort Report](#study-spottah-effort-report)

## Overview

Finding study spots on campus outside of the library can be hard, especially if you are looking for a specific vibe or certain amenities. Study Spottah is an application that will allow UHM students to ground source a list of “hidden gem” study spots and classify them by amenities and other descriptive labels. Users will be able to view and filter the table of different study spots, and they could potentially propose new study spots or leave comments about the quality of the study. Some of these descriptive labels for a study spot include:

* Location
* AC or not
* Food allowed or not
* Microwave
* Chargers
* Windows
* Group study allowed

There will also be a place for students to communicate about the current conditions of study spots around campus, which students can upvote or downvote based on accuracy. Students may leave notes such as

* Loudness levels
* Traffic (busy or not)
* Available seating
* Quiet Level (scale 1-5)

These will be cleared at the end of every day.

Finally, we will also have a page with TheBus and The Rainbow Shuttle arrivals on campus for students to quickly check in one spot how to get to and from campus.

## Link to Github Organization and repositories
* [Github organization (consonant soup)](https://consonant-soup.github.io/)
* [Study spottah](https://github.com/Consonant-Soup/Study-spottah)

## Team Contract 
* [consonant soup team contract](https://docs.google.com/document/d/1zLvfQsi138oT05DhuDPLJJZ2WlT4zhGeST0PmfX52yw/edit?usp=sharing)

## Deployment

* [Study Spottah: Deployed on Vercel](https://study-spottah.vercel.app/)

### User Guide
This section provides a walkthrough of the Study Spottah interface and its capabilities

### Landing Page

The landing page is first presented to the users when they visit the study spottah website. Here, users can see our mission, a list of study spots around campus, and a quick summary of what study spottah offers. They can also view a list of incoming transit around the UH Manoa Campus, which includes TheBus and the Rainbow Shuttle. 

![](images/Landing_mockup1.png)

![](images/Landing_page2.png)

### Sign in and Sign up

To use Study Spottah's advanced functionality like posting notes, downvoting and upvoting other users' notes, and leaving feedback on study spots, and scheduling a study session, users may click on the "sign in" button in the top right corner of the landing page. 

On the sign-in page, an email address and password are required. 

If you don't already have an account, press "sign up" at the bottom of the sign-in page. Upon signing up, the users will be redirected directly to the profile page to make a profile.  

![](images/signin_mockup.png)

### User Home page

Once users are signed in, additional functionality will become accessible in the navbar. Some functionality includes:
- Scheduling a study session and invite other users.
- Report a new spot.
- Report changes to a spot profile.

![](images/Landing_mockup1.png)

To browse study spots, users can use the map or the list version to view study spot profiles. To make it easier for users to find the perfect study spot, users can use the filters, and only study spots with certain amenities will be displayed.

- Map

![](images/Landing_page2.png)

- List

![](images/M3_List.png)

### Transit

To help you reach your study spot, a transit page are available in the navbar. Here, the map displays The Bus and Rainbow Shuttle schedules. 

![](images/Transit.png)

### Scheduling a Study Session

To schedule a study session with another user or by yourself, click the Schedule page on the navbar. Choose either map or list to display the avilable spots. Click the location of the study spot and click "Schedule here".

![](images/Schedule_page.png)

Pick a date and time for your study session. Note that sessions cannot be scheduled on the same day. 

![](images/Schedule_addDate.png)

Users can schedule a study session by themselves or invite another user. A study session can also be made public, allowing all users to join a study session.

![](images/Schedule_inviteUsers.png)

### Live Study Spot Reports and Review

At the bottom of each study spot profile, there is a comment section. Users can use this comment section to let others know about current condition of the spot, their thoughts about the location, or any other things users want others to know. Users can also upvote or downvote a spot.

![](images/Comments.png)

### Reporting a New Study Spot and Requesting Edits to a Study Spot Profile

#### Reporting a new study spot

If a user finds a study spot around campus and wants to share with others, they can report its location. Click "Report a Spot" in the navbar. This will redirect the users to a form. All fields with * are required, while the rest are optional. Optional fields does not have to be accurate. Once submitted, the form will be sent to admin for review.

![](images/AddSpot_form.png)

#### Requesting edits to a study spot profile 

Users may find details in the study spot profile to be innacurate, so to request an edit to a study spot profile click "Report Changes" button at the bottom of the study spot details. This will redirect the user to an edit form, with the same fields as the add spot form. Here users can fill out all the changes needed. Once submitted, the form will be sent to admin for review.

![](images/EditSpot_form.png)
 

## Community Feedback

### Study Spottah feedback 

#### Website Feedback
- Website design is nice and clean. 
- UI is intuitive.
- Very nice design easy to use.
- I like the easy to understand details of the interactive map.

#### Improvement Suggestion
- A button that recenters the map around Manoa Campus.
- The stop signs are hovered over, it should have the stop number and stop information.
- Add a way to view other users when on Step 2 of the "Schedule a Study Session" process. "(Step 2) It's a mandatory step, but I have no way of finding any other users to invite and move on".
- Allow users to schedule a study session without inviting anyone (i.e., make Step 2 optional). 
- When adding a spot, the website should highlight what required details the user is missing and display some kind of error message instead of just moving you back to the top of the page.
- Allow public viewing of scheduled study sessions (provided the user who created it sets it to be a public one. Like a toggle when creating the session).
- Text is a bit small for some parts of the site, like the Study Spot list and the stop details on the Transit page.
- There's no space in "Don't have an account?Sign up" and "Already have an account?Sign in". This bothers me greatly.
- Need to put more Bus Schedules.
- Add a page where users can see who sent them an invitation.

#### Suggested Future Feature
- Have an update for other traffic.

### Any other feedback? 
We are interested to hear your experience using Study Spottah! If you have any issues using the app, please let us know. You can reach us here: [Forms](https://docs.google.com/forms/d/e/1FAIpQLSenp7E5Y5b9KrcjjkEV6bqSgGK-z3fcL2y7GHnJN2wzRxbloQ/viewform?usp=publish-editor)

## Developer Guide

### Folder Structure

```
src/
  app/
    page.tsx / page.module.css                        Study Spottah homepage
    layout.tsx / providers.tsx                        App shell and auth/session providers
    globals.css                                       Global styles
    not-found.tsx / not-authorized/                   404 and access-denied pages
    auth/{signin,signup,signout,change-password}/     Login, signup, sign-out, password change
    schedule/                                         Login-protected scheduling (page, calendar, server actions)
    spots/
      study-spot-overview/                            Browse all study spots (list + details)
      [slug]/                                         Spot detail page with comments/discussion
      new/                                            Report a new spot
      preview/                                        Spot preview
    profile/                                          Login-protected user profile
    admin/                                            Admin spot management
    add/ , edit/[id]/                                 Add / edit item forms
    api/
      auth/[...nextauth]/route.ts                     NextAuth handler
      cron/meeting-reminders/route.ts                 Meeting reminder cron endpoint
      transit/{stops,thebus}/route.ts                 Transit stops + TheBus adapter (server)
  components/
    Navbar.tsx / Navbar.module.css                    Navbar + scoped styling
    Footer.tsx                                        Shared footer
    LoadingSpinner.tsx , FeatureStubPage.tsx
    Spot*.tsx                                         Spot card, list, map, panel, profile, admin, view toggle/context
    spots/                                            Spots section, toolbar, study-spots list/map, data + helpers
    Schedule*.tsx                                     Calendar, invite form, invites panel
    AddSpotForm / AddProfileForm / Add|Edit|Stuff forms
    transit/                                          TransitPage, TransitMap, StopSign, Transit.module.css
  lib/
    auth.ts , authOptions.ts , page-protection.ts , prisma.ts
    dbActions.ts , validationSchemas.ts , profile-queries.ts , spot-comments.ts , seedFirstFloorSpot.ts
    transit/{arrivals,data,geo,hea,officialStops,schedule,shuttle,types}.ts
  proxy.ts , seed.ts
prisma/                                               Schema, seed, and migrations (through spot comments)
.env.example / .env.local.example / sample.env        Environment templates
```

### Run locally

1. Install Node.js and PostgreSQL. Extract this ZIP into a *new* folder to test first; don't overwrite your team repository until you've reviewed the diffs.
2. Copy `.env.example` to `.env` and replace `YOUR_PASSWORD` with the actual password for a **local PostgreSQL** user. Ensure the `study_spottah` database exists, or point `DATABASE_URL` to your existing database.
3. Generate a fresh auth secret with `npx auth secret` or `openssl rand -base64 32`, and put it in `AUTH_SECRET` in `.env`. Do **not** copy real secrets into GitHub.
4. If you prefer, copy `.env.local.example` to `.env.local` for the transit flags (not required when defaults are used).

```powershell
npm install
npx prisma generate
npx prisma migrate dev
npm run seed
npm run dev
```

Visit `http://localhost:3000` for the original Study Spottah home, and `http://localhost:3000/transit` for the integrated route. After database seeding, the original issue-1 sample accounts are documented in `config/settings.development.json`; default seed password is `changeme` in the supplied template. For local-only use, do not use that password in production.

### Verify navbar by session state

- **Signed out:** Home, Transit, and Login should appear. Schedule a study session, Create/report a new spot, and Profile should not be visible in the navbar.
- **Signed in:** Home, Schedule a study session, Transit, Create/report a new spot, and Profile should appear; Login should be replaced with profile/account controls.
- `/schedule` and `/spots/new` are protected server-side using issue-1 auth helpers; hiding a link is not the only access control.

## Development History

### Milestone 3:
* [Github Page of Milestone 3](https://github.com/orgs/Consonant-Soup/projects/8)

M3 Progress Screenshots: 
- Added a functionality that allow users to request changes to study spot details.
![](images/Request_edit.png)

- Restructure the add spot form to make it easier for user to fill out and make it look cleaner.
![](images/M3_form.png)

- When scheduling, users can now select the spot from the map.
![](images/Schedule_page.png)

- Added more study spots in the list.
![](images/M3_List.png)

- Cleaned up admin dashboard and modified to integrate added spot edit request functionality.
![](images/M3_Dashboard.png)

- Added images to study spot profiles. 
![](images/M3_SpotprofileImage.png)

### Milestone 2: December 1, 2026
* [Github Page of Milestone 2](https://github.com/orgs/Consonant-Soup/projects/6)

M2 Progress Screenshots:
- Prisma Studio, showing all the created databases
![](images/prisma_studio.png)

- Updated Transit w/Da Bus API
![](images/updated_transit_1.png)
![](images/updated_transit_2.png)
![](images/updated_transit_3.png)

- Added Admin Dashboard
![](images/admin_dashboard_1.png)
![](images/admin_dashboard_2.png)
![](images/admin_dashboard_3.png)

- Added New Study Spots (linked w/database)
![](images/updated_home_page_spots.png)

- Updated Scheduling to Invite Users
![](images/updated_scheduling.png)

- Added Playwright Tests
![](images/test_cases.png)


### Milestone 1: Mockup development
* [Milestone 1](https://github.com/orgs/Consonant-Soup/projects/5)
In terms of effort, this Milestone took a collective effort of about 8-9 hours. We met three times, twice outside of class. And we each spent about an hour or two mocking up our respective pages.

### M1 Progress Screenshots:

* Landing Page

![](images/Landing_mockup1.png)

![](images/Landing_mockup2.png)

* Sign in and sign up

![](images/signin_mockup.png)

* User Home page

![](images/Landing_mockup1.png)

![](images/Landing_mockup2.png)

Users can also toggle between a list view and a map view.

![](images/Landing_listVer.png)

* Schedule a Study Session

![](images/Schedule_mockup.png)

After clicking the location of the study spot, the user will be able to pick the day, start time, and end of the study session. 

![](images/Schedule_mockup2.png)

After entering the date and duration of the study session, they can invite other users to study with.

![](images/Schedule_mockup3.png)

![](images/Schedule_mockup4.png)

* Filter page and Community reports

![](images/Filter_mockup.png)

* Study Spot profile and Review

![](images/Create_reportNewSpot.png)

* Transit

![](images/Transit_mockup1.png)

![](images/Transit_mockup2.png)


## Future enhancements
- Users without or without an account may look for locations without signing up
- Users with an account may leave reviews or feedback to study spots
- Users can view study spots and transit together on one map

## Team

Study Spottah is designed, implemented, and maintained by Mija Wheeler, Tishya Chhabra, Brian Yao, Trynt Gregory, and Lourine Lalican.

## Study Spottah Effort Report

[Spreadsheet](https://docs.google.com/spreadsheets/d/1JrOVbd8xWAheEa233Ai8s_pkIVJ4QQMODUhwIOehrz0/edit?gid=464805338#gid=464805338)
