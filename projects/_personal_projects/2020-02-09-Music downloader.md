---
layout: post
title:  Music Downloader - JavaFX GUI
subtitle: A GUI for downloading songs
thumbnail-img: /assets/img/music_downloader_thumb.png
tags: [Java, JavaFX, Music]
comments: true
---

This app is a graphical user interface for downloading music on the internet like youtube or soundcloud.
I basically made this app to make downloading songs easier. I found out about youtube-dl, a console application
that's made for downloading videos from youtube. As I was using it quite often I wondered if I couldn't make it more accessible to normal users.
After all console-apps aren't very user-friendly, so I decided to make a GUI in JavaFX, as this was the technology I was learning about in school.

### Usage:
![downloading a playlist](/assets/gifs/music_downloader_usage.gif){: .mx-auto.d-block :}
*downloading a playlist*

To use this app, I simply copy a youtube/soundcloud url into the field and press download.
There are 2 options: download a song or download a playlist.

![updating the app](/assets/gifs/music_downloader_update.gif){: .mx-auto.d-block :}
*showing navbar options*

In settings I added a way to update the underlying app (youtube-dl), you simply press update and the app handles the rest.

Thanks for reading!


