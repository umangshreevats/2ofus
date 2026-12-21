# 2ofus

It is an app for couples, to manage their relationship conflicts, build deep bonding with each other, and have the best experiences. It features different features designed to support their journey to stay as an expressive and understanding couple.

### NOTE: Use test credential in reviewer notes for testing

## How I build it: 

The platform is built using several different technologies, along with several different system design features, and a strong appealing warm and playful and intriguing UI.

The platform is interactive for couples to explore different features involving their past memory collections, hobbies and preferences shared with one another, and also save the details of their relationships like status, anniversary etc.

The platform has two users  as the couple profile, which would be a private space for these two, with all the different features such as album management, couple data saving, different features such as quizzes and sharing of thoughts.

The platform ui was planned to feel appealing to different couples, having vibrant themes, which couples can pick on their own choices.

The backend included core designed features to safeguard the couple profile’s sensitive information that a user won’t like to get public, for example saving images privately to avoid their public access, encrypting most of the things such as notes written by couples, or liking and unliking, to prevent the exploitation of them outside, also to design the app routing in such a manner no user can access different user’s informations, and can only work on their data.

The development happened feature-by-feature rather than giving priority to one part of the application such as frontend or backend. I began with creating landing pages, authentication services, and user tables to manage the user data such as username, profile image, firstname, date of birth etc. 
Later I focused on searching and filtering the other users and to send them couple profile/connection requests, and the handling of these requests by the users.
Then I focused on the major features of the application, the couple profile, and how will the two partners will work together on that side together. Implementing core features of the application such as album, and quizzes. Designing overall application

Later I focused on small patches and minor details and bug fixes.

## Features: 
Signup and login

Profile Management: Create and manage personal profiles, and couple profiles.

User Search: Search for their partner to find them and form a couple profile with them.

Notifications

Couple Requests: Users to send, accept, or reject couple requests, giving them full control over whom they connect with.

Tell & Get: Allowed couples to share their thoughts, feelings, likes, and dislikes with each other.

Album: Designed a private album where couples can store their memorable photographs and notes.

Quiz: Personalised quiz feature where couples can create questions for each other and check how well they know their partner.

Data Encryption: Server side encryption for sensitive information before storing it in the database

Storage Management: Image uploads and storage for profile pictures, couple albums, and other application features.

## Problems in Project
Some profile images displayed in notifications are not properly rounded, resulting in inconsistent image styling.

Occasionally, quizzes may remain unsubmitted due to potential submission issues.

Profile Image styling might feel inconsistent in some devices(default image).

## AI Disclosure
Minor ui improvements, mobile responsiveness issues, component alignments, and layout improvements

Assistance in identifying and debugging issues relative to authentication, profile, searching, pagination, image handling, and other component behaviours.

Guidance for the documentation of supabase buckets, real time connections, and database structures.

In understanding the encryption for encrypting the data of couples.

Brainstorming of certain features such as quizzes.

Assistance in fixing and understanding how a component should work that were showing troubles in the UI initially.

Identify problems with image paths, profile image deletion, and image component’s sizing.

Generate interest catalogue in profile, and add emojis.

Understand new libraries that were used in the platform.


## Credits: 

Some images were taken from https://unsplash.com/

For removing background: https://www.photoroom.com/tools/background-remover 

To check asset authenticity: https://contentauthenticity.adobe.com/inspect

Memories: https://unsplash.com/photos/a-pile-of-old-photos-and-postcards-sitting-on-top-of-each-other-P2aOvMMUJnY

EnvelopeS: https://www.magnific.com/free-vector/love-message-envelopes-set_370012198.htm#fromView=keyword&page=1&position=3&uuid=e052fd28-5ca0-430b-b8d7-5c597aabba52&track=ais_hybrid&query=Pink+envelope

Connecting Hearts: https://www.magnific.com/free-photo/view-red-thread-with-heart-shape_34136582.htm#fromView=keyword&page=1&position=4&uuid=149ff070-51ae-44bf-9fc6-146ea82b2b81&track=ais_hybrid&query=String+tied+into+heart

## Tech Stack
Next.js, Typescript, Tailwind CSS, Supabase

## Screenshots

![Landing](/screenshots/Landing_1.png)

![Working](/screenshots/Landing_2.png)

![Login](/screenshots/Landing_3.png)

![Search/Home](/screenshots/Search.png)


![Couple/Home/Down](/screenshots/Home_2.png)

![Quiz](/screenshots/Quiz.png)

![Liking](/screenshots/Liking.png)
