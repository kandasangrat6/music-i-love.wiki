# Architecture

## Background
In the beginning, I was looking for a free hosting service for this project and found Heroku is one of the candidates, but I don't like the way that we have to wake Heroku instance up before the services will be active. That is a reason why I use an always-on static hosting service from firebase. Anyway, there still be a problem with the nature of API services (in this case, they are Last.fm API / Discogs API / Spotify API) that need a static callback endpoint and/or a secret API key to be configured on the server-side which cannot be implemented (or not secure enough) on the client-side javascript.


Those mean only static site hosting and a database cannot serve this project's objectives. Therefore, I considered using firebase's cloud functions as a callback endpoint but it seems to be required a credit card for registering before we can 'build/deploy' those cloud functions! (even though using the cloud functions is free with limitation). Therefore, again, fall back to using Heroku dyno as a callback endpoint, and finally, designing this project is represented as below.


## Overview

<p align="center">
  <img src="https://res.cloudinary.com/kandasangrat6/image/upload/v1606103214/music-i-love_dfds7v.png" alt="architecture"/>
</p>

