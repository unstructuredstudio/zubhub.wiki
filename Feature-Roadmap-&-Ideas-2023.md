> :information_source: This page lists the Features and Ideas that are being planned for implementation in 2023. These are subject to change as per community discussion and feedback. They have been classified according to individual systems and components either already used in ZubHub or those that could possibly be added to the project. 

# Table of Contents
* [Project Ideas](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2023#Project-Ideas)
* [Detailed Feature Roadmap 2023](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2023#detailed-feature-roadmap-2023)

# Project Ideas
> :information_source: ZubHub is participating in the summer round of Outreachy 2023 with the following ideas. This list is indicative. Feel free to suggest and add more ideas :tada:  
1. [Improve the UI/UX for activity and project creation features](https://github.com/unstructuredstudio/zubhub/issues/557)
2. [Implement UX/UI for new users and grouping feature](https://github.com/unstructuredstudio/zubhub/issues/559)
3. [Generate UX ideas and create wireframes and mockups to guide the development of new features](https://github.com/unstructuredstudio/zubhub/issues/561)

# Detailed Feature Roadmap 2023

## 1. User Roles

### 1.1 Moderator

**:yellow_circle: `Status:` `Partially Completed` :medal_sports: `Owner:` `Hack4Impact UIUC`**

Define a new user role “moderator” that can be assigned by a staff member from the backend. Moderator role can moderate comments, edit projects (description, images etc).

## 2. Projects

### 2.1 Recommended projects 

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Recommended projects are shown when a user submits their projects. “More Like this” section on each project page which allows users to explore similar projects.

### 2.2 Video Compression

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

On the fly video compression should be done to allow users to upload large videos easily. Temporarily allow limit to be increased when needed

## 3. Admin Panel

### 3.1 UX Overhaul

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Current ZubHub admin panel is built using the default Django Admin interface and requires a decent amount of UX rework. While most of functionality exists, the locations of items in menu as well as general look and feel of the admin interface remains confusing. We can either consider working on creating a completely new admin interface as part of ZubHub frontend itself or work towards overhauling the Django Admin frontend with themes and such. 

## 4. Account Signup

### 4.1 Robust Password Reset System

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Better password reset system is required which is robust and can be used with multiple modes such as email/phone number, or if a mobile app is used, via push notifications. Notifications should also be sent for changed password as a security feature with ability re recover passwords if two modes of communication are provided (email + phone number) 

## 5. Content Translation

### 5.1 Auto Translation

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Currently, Hindi and English language strings for Zubhub UI have been manually added. It has been observed that auto-translated pages  significantly increase confidence of users. Zubhub there for needs a feature similar to Chrome's auto translation but which can be controlled by toggle/settings easily.

## 6. Events

### 6.1 Event Pages

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Event pages are special pages that can be created/modified and hosted to show upcoming or ongoing events (such as creative workshops). Event pages can be created via _Staff_ or _Educator_ role. Ability to add “sample projects” and user submitted projects to each Event Page. Each event page can be made public or private (a unique link is generated but not showcased under "Events"). Admin can add users to events (single and bulk add) which sends notification to users and admin (Similar interaction to Eventbrite/Meetup)

### 6.2 Live Events

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Ability to add a live meeting on the Event Page when the user is creating an event page. Live meeting starts on the page when event starts and can be removed, turned off by event owner. Users who are registered can join live meetings. If event is public, anyone can join live meeting. _Staff_ can export list of attendees post event (get feedback on event)

## 7. Accounts

### 7.1 Group Accounts

**:yellow_circle: `Status:` `Partially Completed` :medal_sports: `Owner:` `--`**

Groups are a group of creators and educators working together to create projects. For example, "Bikaner Cardboard Makers" that could be 4-5 students from Bikaner that make cardboard based creative projects. Groups get their own Group Profiles which resemble a creator profile but have identifying features showing that this is a group (shows list of members, all collected projects etc.) Groups have the same features as creators (followers, project count etc) but also have special badges when available based on the whole group’s activities.

### 7.2 Group Management

**:yellow_circle: `Status:` `Partially Completed` :medal_sports: `Owner:` `--`**

Allow group management by Educators and Staff roles (creating groups,add members, delete members, edit group profile etc.)