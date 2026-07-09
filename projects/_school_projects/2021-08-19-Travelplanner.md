---
layout: post
title: Travelplanner - UWP app
subtitle: A windows app to help with your travel planning needs
thumbnail-img: /assets/img/travelplanner_thumb.png
tags: [C#, .NET Core Web api, Universal windows (UWP), SQL, SQL Server, XAML, Razor]
comments: true
---

For the course 'Native apps - Windows' we were assigned a project in UWP. In this project we had to create a UWP app using xaml and c# for the front-end. The app was connected to an sql server database which was made possible using .NET web api.
The goal of the app was to make a travelplanner, complete with packinglists containing items as well as tasks, data for each journey like (Start destination, start time, ...), an itinerary for the activities and the possibility to check off items from your packinglists.

### Implementation:

![login](/assets/img/travelplanner_login.png)
*login screen*

The first thing you'll notice when starting the app is a login screen. The login was a must as each user has different packing lists and travels.

![holiday trips](/assets/img/travelplanner_reizen.png)
*Main screen*

After logging in your homescreen will contain all your holiday trips, here all core information of a trip is listed, as well as an itinerary for your activities and a list containing packinglists for each trip.

![tasks screen](/assets/gifs/travelplanner_taken.gif)
*Tasks screen*

The tasks screen contains everything you need for editting and adding tasks, which you can later add to a packinglist.

![tasks screen](/assets/gifs/travelplanner_items.gif)
*Items screen*

The items screen contains everything you need for editting and adding items which you can later add to a packinglist. All items are separated by category. To add items you can select an existing category or create a new one. 

![editting trip information](/assets/gifs/travelplanner_reizen_edit.gif)
*Editting trip info*

To edit information concerning a trip, you have to switch over to 'editting mode', now every textfield has become edittable and you'll be able to change everything. After you're done simply switch back over to viewing mode.

![adding trips](/assets/gifs/travelplanner_reizen_toevoegen.gif)
*Adding trips*

To add a trip simply click the edit button on the bottom of the drawer, this will give you an empty screen where you can input all your information by going over to editting mode.

![packinglists](/assets/gifs/travelplanner_packinglist.gif)
*Packinglists*

A travelplanner wouldn't be complete without a packinglist, to acces your packinglists you need to go over to a trip and add a new one or change an existing by clicking on it. Here all your items and tasks will be available for adding and deleting. After you're done completing a task you can check it off, the trip screen will show a progressbar which will reflect your checked items amount.

Happy travelling!
