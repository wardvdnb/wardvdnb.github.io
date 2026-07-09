---
layout: post
title: HIER. - Website & Mobile app
subtitle: A Blazor Website & Android app for an office space rental agency
thumbnail-img: /assets/img/hier_thumb.png
tags: [Blazor, .NET Core Web api, Android, Kotlin, C#, REST Api, SQL, DevOps, Auth0]
comments: true
---

For my final project at HoGent we were tasked with developing a web app and mobile app for the course "Devops Project". I was part of the developer team consisting of 5 people, including me. The other team, the "Ops" in "DevOps" was a group of 4, who took care of the deployment process. The website was developed in Blazor, a technology developed by Microsoft for making single page applications in C#. The mobile app was made for Android devices, using Android Studio and Kotlin for development. Both the website and the Android app made use of a REST API we wrote in ASP.NET Core. For the login and registration process, Auth0 was used. This project was also comissioned by a real client, an office space rental agency situated in Aalst, called HIER.

### Functionalities:

During the implementation proces we made sure to follow the company's guidelines for style, using the colors & graphical user interface that were in line with their tastes.

Both the website & mobile app have following features:

- Login functionality for both admin & customer
![login](/assets/gifs/hier_coworking_login.gif)
*customer login on website*

- Customers can make, delete and view reservations for a "Coworking" seat which is a spot in one of HIER.'s coworking rooms. They can then use this to study, work or socialise with the other people in the coworking room.
![coworking reservation](/assets/gifs/hier_coworking_reservatie_website.gif)
*coworking reservation process on website*

- The mobile version has the exact same functionalities, but the interface is optimized for the best user experience.
![delete reservation](/assets/gifs/hier_list_mobile.gif)\
*deleting a reservation on mobile*

- Customers can make, delete and view reservations for Meetingrooms, which they can use for holding meetings.
![meetingroom reservation](/assets/gifs/hier_coworking_reservatie_website.gif)
*meetingroom reservation process on mobile*

- Administrators have an overview of all reservations. They can approve and decline reservations as they see fit and send a message to their customer for clarification.
![admin reservation approval](/assets/gifs/hier_zaal_keuren.gif)
*admin approving reservations on website*

The biggest and hardest project yet, it wasn't easy, but we pulled through and it was a great learning experience.

Thanks for reading!
