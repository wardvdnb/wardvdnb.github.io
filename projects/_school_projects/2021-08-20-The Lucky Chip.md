---
layout: post
title: The lucky chip - Angular app
subtitle: A basic slot machine
thumbnail-img: /assets/img/theluckychip_thumb.png
tags: [Angular, .NET Core Web api, JavaScript, TypeScript, C#, REST Api, SQL, SQL Server, Cypress, Integration testing]
comments: true
---

During my second year in college we were assigned a solo project for a course called "WebApps 3". This SPA (single page application) was to be developed in Angular, one of the most popular JavaScript frameworks. For the back-end .NET Core Web API was used and a traditional REST api was arranged. When it came to testing, we were required to implement some integration tests with Cypress. During the implementation process, I made sure to stick to the best practises, added validation in the front-end and route-protection in the back-end. As an "extra" I chose to deploy my app to the web using Azure, which allows you, the reader, to view and play my game by following this link: [link to web app](https://red-wave-086c48e03.azurestaticapps.net/). 

![game screen](/assets/gifs/lucky_chip.gif)
*game in action*

### Game details:

Seeing as I'm big into games, I decided to develop a slot machine. You're probably familiar with the concept of slot machines, but for the sake of clarity I'll explain anyway. The way my app works is as follows: you make an account, you get some balance to work with and you can basically start spinning the slot machine. There's an input field where you can put your bet size, in case of a win the slot will return a value based on the size of your bet. There are 20 lines which result in a win if you have 3 or more symbols on that line. Every symbol has another value assigned to it. A win is shown by showing a blue border on the winning line.

![shop screen](/assets/img/theluckychip_shop.png) 
*shop screen*

Finally, the app has a shop section where you can "buy" items with your balance, these items will then appear on your profile.

### Integration tests:

As a requirement we had to implement some tests using Cypress, a framework that's used to write end-to-end tests. An example of a test I implemented goes as follows: the user logs in then moves to the game page and fills in an invalid value in the betting field. The system will then check if a validation message was shown to the user and that the "play" button is disabled.

As always thank you for reading, and happy spinning!
