---
layout: post
title: "Steam Gaming Dashboard: Visualizing Playtime and Recommendations"
subtitle: Interactive visual analytics for playtime, achievements & personalized recommendations
tags: [Information Visualisation, Steam, Data Visualization, Python, Plotly, Dash]
thumbnail-img: /assets/img/infovis_thumb.png
comments: true
full-width: true
---

For the course *Information Visualisation* at Vrije Universiteit Brussel, we developed an interactive web dashboard that visualizes player behavior and recommends games based on a user's Steam library.  

This post focuses on the **Profile** and **Recommender** pages, which I worked on. The functionalities include: exploring user playtimes, achievement timelines, and personalized game recommendations.

## Motivation

The goal of these pages was to:
- Give users a personal overview of their gaming habits  
- Surface interesting insights through interactive visuals  
- Recommend new games aligned with their interests  

We achieved this using dynamic visualizations built with **Plotly** and **Dash**, powered by data from the Steam API (for user information) and a the Steam Games dataset.

## Profile Page

### User Playtimes - Stacked Barchart

The **stacked barchart** gives a quick overview of how the user’s total playtime is distributed across different genres.

- **Data:** User’s game library (Steam API) + genres (Steam dataset)  
- **Interaction:**  
  - Slider to adjust how many games are displayed  
  - Click legend items to toggle genres  
  - Click on a bar to update linked charts  
- **Design Choice:** Stacked barcharts offer a high-level overview without overwhelming the user, even with many genres. Colors help distinguish genres.

![stacked barchart](/assets/img/infovis_stacked.png)

*Playtime distribution across genres*

### User Playtimes - Horizontal Barchart (Genre Detail)

To address the cluttered nature of the stacked barchart, we added a **horizontal barchart** showing detailed playtimes for all games in the clicked genre.

- **Interaction:** Triggered by clicking on a game in the stacked barchart.  
- **Design:** Simple, clean bar chart to focus on a single genre at a time.

![genre barchart](/assets/img/infovis_horizontal.png){: height=50% :}

*Detailed view for one genre*

### Achievement Timeline

This **scatterplot timeline** visualizes achievements in ascending order of unlock date on the x-axis, with rarity (global unlock percentage) on the y-axis.

- **Encoding:**  
  - **Color and shape** both encode achievement rarity tiers (4 tiers)  
  - Hover tooltip shows unlock date, name, and rarity %  
  - Double-click legend to isolate a tier
- **Design Choice:** By using both color and shape channels, the plot remains accessible to colorblind users. We chose not to connect dots to avoid visual clutter.

![achievement timeline](/assets/img/infovis_achievement.png)

*Achievement unlock timeline with rarity tiers*

## Recommender Page

### User vs Friends Panel

While the **implementation** of this panel was handled by a teammate, I showcased it in the demo and integrated it with the dashboard flow.  

This visualization compares the user's playtime distribution with that of their friends using **custom spider graphs**. Each spider graph shows either categories or genres. Clicking a label displays the **top 5 games** for that category/genre for both user and friend.

- **Design:**  
  - Blueish tones for the user, reddish tones for the friend  
  - Separate spider graphs for clarity and accessibility  
- **Implementation detail:** Custom spider graph implementation with Plotly scatterplots.

![spider graph](/assets/img/infovis_spider.png)

*User vs Friend spider graph comparison*

### Bubble Chart Recommendations

The **bubble chart** recommends the top 5 games (that the user does **not** own) per most-played genre.

- **Axes:**  
  - X-axis: price (USD)  
  - Y-axis: positive review percentage  
  - Bubble size: total number of reviews (popularity)
- **Interaction:**  
  - Hover for details (name, price, genre, reviews)  
  - Click legend to filter genres  
  - Drag to focus on price ranges
- **Design Choice:** Since only 8 genres are shown, we adhered to the 12-color rule for clear distinction.  

![bubble chart](/assets/img/infovis_recommender.png)

*Top game recommendations per genre*

## Implementation Notes

- **Tech Stack:** Python, Plotly, Dash  
- **Data:** Steam API + Steam Games Dataset  
- **Linked Interactions:** Clicking elements in one visualization updates others, enabling smooth exploration of user data.  

## Visualization Demo

Below are short GIF demos of the interactive dashboard pages:  

![Profile page gif](/assets/gifs/infovis_profile.gif) 

*Profile Page - Playtime and Achievement Timeline*  

---

![Recommender page gif](/assets/gifs/infovis_recommender.gif)

*Recommender Page - User vs Friends and Bubble Chart*

