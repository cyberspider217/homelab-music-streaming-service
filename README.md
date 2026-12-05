# homelab-music-streaming-service
An archive of my self hosted music streaming setup

# What is this? Why two containers? 
Navidrome is a self hosted, personal music streaming service.

This is effectively the streaming portion of a self hosted music streaming service. You can play, pause, and skip songs, but that is where Navidrome's functionality ends. It isn't able to find and download more music at the user's request. But, this is where bind mounts and soulseek come into play. 

Soulseek is a peer to peer file sharing network that is typically used for the exchange of music. 

With the web UI of slskd and by using the same directory the Navidrome container uses to store its music, slskd is able to download music directly into Navidrome. Pairing this with a music app designed to interface with the Navidrome server (such as navic, or any other app that utilizes the Subsonic protocol), downloads from slskd will appear in the app! 

Given Navidrome doesn't have a built in downloader (and likely will never have one), this is as close as I could get to mirroring well known music streaming services such as Apple Music and Spotify. 

# Why do this? 
This project was primarily made to mitigate the issue of major streaming services removing users' favorite songs/movies/tv shows from their services without explanation, where users cannot bring them back in a meaningful timeframe. 

# How do I install this? 
Create the Docker network home_net and simply create the two containers using the two yaml files. 
