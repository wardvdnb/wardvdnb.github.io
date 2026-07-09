---
layout: post
title: Software architectures assignments
subtitle: A brief description of three assignments in Scala
thumbnail-img: /assets/img/soft-assignment2-details-page.png
tags: [Scala, Akka Streams, Actors, Design Patterns, MVC]
comments: true
---

For the course *Software Architectures* at Vrije Universiteit Brussel, we were given 3 different assignments, 
testing various aspects of software architecture design.

### Assignment 1:

The first assignment pertained to Akka Streams, it included parsing a csv file, working with a stream of objects and grouping them, then sending the stream through two different pipelines and finally merging the two. A throttling and buffer with backpressure strategy were also employed.

![assignment1 diagram](/assets/img/Assignment1_Diagram.png)
*Diagram of my assignment 1 implementation*

### Assignment 2:

The second task was to make a simple MVC app using Scala Play, a framework for building web apps in scala.
The website itself was to be a social media networking one, where a user is able to comment on, like and share pictures with the other users.

- Register page
![assignment2 register](/assets/img/soft-assignment2-register-page.png)
*User register*

- The home page contains all users' images, together with a like button and two sort buttons at the top.
![assignment2 home](/assets/img/soft-assignment2-home-page.png)
*Home page*

- The details page of an image contains a larger version of the image, together with all comments that users left on this image,
additionally it contains a comment field for the logged in user to leave a message.
![assignment2 details](/assets/img/soft-assignment2-details-page.png)
*Details page*

- A "share picture" button in the navigation bar leads the user to a form which they can use to post their own images.
![assignment2 share](/assets/img/soft-assignment2-share-picture-page.png)
*Share page*

### Assignment 3

The last assignment was one on actor-based design patterns. Without going into much detail, we were to implement the task using Akka Typed, an api for using actors in scala. In addition to this, we had to use two patterns from the following list: Forward Flow, Aggregator, Domain Object, Business-Handshake, Managed Queue.

![assignment3 diagram](/assets/img/Assignment3_Diagram.png)
*Diagram of my assignment 3 implementation*

Thanks for reading!
