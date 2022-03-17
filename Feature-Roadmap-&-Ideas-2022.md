> :information_source: This page lists the Features and Ideas that are being planned for implementation in 2022. These are subject to change as per community discussion and feedback. They have been classified according to individual systems and components either already used in ZubHub or those that could possibly be added to the project. 

# Table of Contents
* [Project Ideas](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2022#google-summer-of-code--outreachy-2022)
* [Detailed Feature Roadmap 2022](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2022#detailed-feature-roadmap-2022)
* [FAQs](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2022#faqs)

# Project Ideas
> :information_source: This list is indicative. Feel free to suggest and add more ideas :tada:  
## 1. User Profile Enhancement
Currently, each user gets their own public profile when they create an account. Here is an [example](https://zubhub.unstructured.studio/creators/suchakra). The public profile currently consists of basic description of the user, a count of followers, a showcase of projects and a public comments "wall". We wish to enhance the user profile by adding a few more features such as **engagement stats** and **public badges** that the users can showcase. This feature will enhance a young creator's public profile and boost their confidence. A good showcase acts as a feedback loop where they would want to engage in more creative projects with their peers and show their profile with more confidence to their teachers/educators. 

:information_source: **`More info:`** This feature is currently on the feature roadmap in Section [11. User Profiles](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2022#11-user-profiles)  
:hammer_and_wrench: **`Skills Required:`** ReactJS, Python, PostgreSQL      
:teacher: **`Possible Mentors:`** Ndibe Raymond Olisaemeka (Code), Suchakra Sharma (Design)  
:timer_clock: **`Expected Project Duration:`**  350 hrs  
:star: **`Difficulty Rating:`** Medium  

## 2. ZubHub Mobile App
On popular demand from the kids that Unstructured Studio works with, a mobile app for ZubHub is now being planned. In its initial version, the mobile app would have **all features** that Zubhub currently provides - creation of accounts, projects, uploading videos/images,  comments, discussions etc. The app would use the same ZubHub cloud APIs when the internet is available. In absence of internet, the app should allow creation of projects in draft mode. Users can later upload the projects and content on the ZubHub when they are connected. We want to support Android platform on relatively in-expensive mobile phones

:information_source: **`More info:`** This feature is currently on the feature roadmap in Section [6. ZubHub Mobile App](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2022#6-zubhub-mobile-app)  
:hammer_and_wrench: **`Skills Required:`** React Native, Android App Development,     
:teacher: **`Possible Mentors:`** Suchakra Sharma (Code/Design), Srishti Sethi (Code), Chaitanya Kamtham (Code)  
:timer_clock: **`Expected Project Duration:`**  350 hrs  
:star: **`Difficulty Rating:`** Hard  

## 3. Allow creation of learning activities on ZubHub web app
Based on feedback from educators, a critical feature we are planning on is to allow the creation of learning activities on ZubHub web app. Currently, the learners and educators browse the activity on a different website, hosted by Unstructured Studio "http://kriti.unstructured.studio," which is based on Ghost, a blogging platform solely administered by Unstructured Studio team members. This new feature will allow users to engage with the activities directly on ZubHub and educators to upload/manage their ideas on the web app for free use globally. This feature will also be beneficial if educational organizations want to host a custom installation of ZubHub and build a community around their own content. We want the feature to support content creation in a similar format as on the "Kriti website." (e.g., https://kriti.unstructured.studio/messaging-station/).

:information_source: **`More info:`** This feature is currently on the feature roadmap in Section [7. Activity Ideas](https://github.com/unstructuredstudio/zubhub/wiki/Feature-Roadmap-&-Ideas-2022#7-activity-ideas)  
:hammer_and_wrench: **`Skills Required:`** ReactJS, Python, PostgreSQL     
:teacher: **`Possible Mentors:`** Srishti Sethi (Design), Chaitanya Kamtham (Code), Ndibe Raymond Olisaemeka (Code)  
:star: **`Difficulty Rating:`** Easy 

## FAQs
**Q: What technical Skills do I need to work on ZubHub**

A: For ZubHub Web Platform, ReactJS, Python 3+ (Django Framework knowledge is a plus) and Docker. For the upcoming ZubHub Mobile app, knowledge of React Native, packaging of Android applications is valuable. For both of these projects, UI design skills are quite useful as well. Please see individual requirements in the ideas above for more info. 

**Q: Can I suggest some more feature ideas? If yes, how?**

A: We are using Github Discussions to ideate over new features before they are matured and added to this wiki. You can submit an idea by creating a New Discussion [here](https://github.com/unstructuredstudio/zubhub/discussions/new). Make sure you select the Category as "Idea"  

# Detailed Feature Roadmap 2022

## 1. Notifications

### 1.1 Notifications System 

**:green_circle: `Status:` `Accepted` :medal_sports: `Owner:` `Hack4Impact UIUC`**

Send Whatsapp Message/email/Webapp/Mobile app notification  for each clap, view and comment, password reset or any other event that is relevant for the user. New notifications show a green dot on the avatar. They are also shown as floating green notifications (eg. ones we see when new project is created)

### 1.2 Notification List 

**:green_circle: `Status:` `Accepted` :medal_sports: `Owner:` `Hack4Impact UIUC`**

Web and mobile apps also get a notification center where the last 15 notifications are saved. Users can reach this by clicking on Avatar and clicking "Notifications" from the menu. Accessing the center clears the unread notifications indicator (green dot)

## 2. User Roles

### 2.1 Moderator

**:yellow_circle: `Status:` `Partially Completed` :medal_sports: `Owner:` `Hack4Impact UIUC`**

Define a new user role “moderator” that can be assigned by a staff member from the backend. Moderator role can moderate comments, edit projects (description, images etc).

## 3. Projects

### 3.1 Draft Mode 

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

A new project when created is automatically saved in draft mode. If the user does not click “Publish” then the project just gets saved and is shown in the user’s profile with a “draft” tag. All the content in the project (video, description text etc.) gets saved. 

### 3.2 Recommended projects 

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Recommended projects are shown when a user submits their projects. “More Like this” section on each project page which allows users to explore similar projects.

### 3.3 Video Compression

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

On the fly video compression should be done to allow users to upload large videos easily. Temporarily allow limit to be increased when needed

### 3.4 Social Share Buttons on ZubHub Projects

**:green_circle: `Status:` `Accepted` :medal_sports: `Owner:` `Hack4Impact UIUC`**

When users share, they also get a dynamic feature image of the project with image, short description, title and creator (just like Github)

### 3.5 Tags and Categories Restructure 

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Tags and categories both in the project form feels like we are asking for the same thing twice. Improve tags such that anyone can pick from an existing list of tags and propose new ones. An idea is to use categories as breadcrumbs based navigation and remove them from project headings

## 4. Admin Panel

### 4.1 UX Overhaul

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Current ZubHub admin panel is built using the default Django Admin interface and requires a decent amount of UX rework. While most of functionality exists, the locations of items in menu as well as general look and feel of the admin interface remains confusing. We can either consider working on creating a completely new admin interface as part of ZubHub frontend itself or work towards overhauling the Django Admin frontend with themes and such. 

## 5. Account Signup

### 5.1 Robust Password Reset System

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Better password reset system is required which is robust and can be used with multiple modes such as email/phone number, or if a mobile app is used, via push notifications. Notifications should also be sent for changed password as a security feature with ability re recover passwords if two modes of communication are provided (email + phone number) 

## 6. ZubHub Mobile App

### 6.1 First Version

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

A completely new mobile app built using similar technologies and having similar UX as the existing web app with 1:1 feature parity

### 6.2 In-app Video/Image Capture

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Ability to capture project video and images while making and document the process with help from guided instructions and upload it on Zubhub Essentially, take important features of existing [Zub](https://github.com/unstructuredstudio/zub) app and add them to the first version of ZubHub app 

## 7. Activity Ideas

### 7.1 Activities Integration in ZubHub

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Integrate [Kriti Activities](https://kriti.unstructured.studio) into ZubHub as top level activities page. Each activity gets a page which contains text, a link to download resources (facilitator guide, activity guide), text about activity and various sections (Age group, materials, inspiring examples, artists etc.) Activities are searchable, can be created by educators or staff from backend/frontend APIs just like projects.

## 8. Content Translation

### 8.1 Auto Translation

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Currently, Hindi and English language strings for Zubhub UI have been manually added. It has been observed that auto-translated pages  significantly increase confidence of users. Zubhub there for needs a feature similar to Chrome's auto translation but which can be controlled by toggle/settings easily.


## 9. Events

### 9.1 Event Pages

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Event pages are special pages that can be created/modified and hosted to show upcoming or ongoing events (such as creative workshops). Event pages can be created via _Staff_ or _Educator_ role. Ability to add “sample projects” and user submitted projects to each Event Page. Each event page can be made public or private (a unique link is generated but not showcased under "Events"). Admin can add users to events (single and bulk add) which sends notification to users and admin (Similar interaction to Eventbrite/Meetup)

### 9.2 Live Events

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Ability to add a live meeting on the Event Page when the user is creating an event page. Live meeting starts on the page when event starts and can be removed, turned off by event owner. Users who are registered can join live meetings. If event is public, anyone can join live meeting. _Staff_ can export list of attendees post event (get feedback on event)

## 10. Accounts

### 10.1 Group Accounts

**:yellow_circle: `Status:` `Partially Completed` :medal_sports: `Owner:` `--`**

Groups are a group of creators and educators working together to create projects. For example, "Bikaner Cardboard Makers" that could be 4-5 students from Bikaner that make cardboard based creative projects. Groups get their own Group Profiles which resemble a creator profile but have identifying features showing that this is a group (shows list of members, all collected projects etc.) Groups have the same features as creators (followers, project count etc) but also have special badges when available based on the whole group’s activities.

### 10.2 Group Management

**:yellow_circle: `Status:` `Partially Completed` :medal_sports: `Owner:` `--`**

Allow group management by Educators and Staff roles (creating groups,add members, delete members, edit group profile etc.)

## 11. User Profiles

### 11.1 Engagement Stats

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

A user's engagement statistics should be created and shown in the user profile publicly (similar to Github). Initially, this can include graph of total project views/time, total comment interactions on other projects, follower count, number of total projects etc.

### 11.2 Badges

**:large_blue_circle: `Status:` `Proposed` :medal_sports: `Owner:` `--`**

Creators and educators get confidence boosting badges (project of the week, 10 projects submitted, Electronics Expert, Artist, etc.) based on various metrics such as tags and categories of projects uploaded, number of cross project comments, based on the milestones they hit (eg Novice, Expert etc) or the role they have (Ambassador, Educator, Staff etc.)
