---
layout: post
title: JavaFX Card Game - Coloretto
subtitle: A JavaFX school project
thumbnail-img: /assets/img/coloretto_thumb.jpg
tags: [Java, JavaFX, Game, MySql, SQL]
comments: true
---

My first year in college we were tasked with making a card game using Java and SQL for the back-end and JavaFX for the GUI.
The game is called coloretto, seeing as this game isn't the most well-known card game, I'll include the rules below.
The project ended up being really fun, we started out by making the app as a console-application. 
After that we built it up to a fully functional JavaFX application with minimal SQL functionality to keep track of scores and save the game state to continue later.

### Rules:
<object data="/assets/pdfs/Coloretto_rules.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="/assets/pdfs/Coloretto_rules.pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="/assets/pdfs/Coloretto_rules.pdf">Download PDF</a>.</p>
    </embed>
</object>{: .mx-auto.d-block :}


### Implementation:

![coloretto gameplay](/assets/gifs/coloretto_gameplay.gif)
*basic gameplay*

The way our app worked was as follows: each turn players choose to draw a card or pick a row, if they picked a row they wouldn't be able to play till the next round.
If they drew a card, they'd choose a row to place it on and it would be the next player's turn. The app is meant to be played on one computer with players taking turns, it supports 4 or 5 player games.

![coloretto gameplay](/assets/gifs/coloretto_view_player.gif)
*viewing other players' hand*

Each player could also look at the other player's score and cards by selecting them in the navigation bar.
Other than that the app had a simple scoreboard and a help button to read the rules.

Thanks for reading!


