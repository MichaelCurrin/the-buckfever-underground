---
layout: home
title: The Buckfever Underground
---

The Buckfever Underground is a South African spoken-word band that plays free-form improvised jazz-rock / post-rock. We perform poetry in English and Afrikaans with experimental music.

> “Good band, that Buckfever Underground… not a lot of people know that.” – Richard Haslop


## Upcoming shows

{% assign unix_now = 'now' | date: '%s' | plus: 0 %}
{% assign shows = site.shows | sort: 'date' | reverse %}
{% assign any_shows = false %}

{% for show in shows reversed %}
{% assign post_time = show.date | date: '%s' | plus: 0 %}
{% if post_time >= unix_now %}
**{{ show.date | date: '%F' }}: [{{ show.title }}]({{ show.url | relative_url }})**
{{ show.excerpt }}

{% assign any_shows = true %}
{% endif %}
{% endfor %}

{% unless any_shows %}
No shows scheduled yet. Watch this space and our social media.
{% endunless %}


## Latest releases

### Liewe Heiden

<div align="center">

{% include image-resize.html
    path='/assets/images/albums/Liewe Heiden cover.jpeg'
    target='https://buckfeverunderground.bandcamp.com/album/liewe-heiden'
    options='500x500>'
%}

</div>

{% assign liewe_heiden = site.music | where: "path", "_music/liewe-heiden/index.md" | first %}

{{ liewe_heiden.production }}

{{ liewe_heiden.content }}

### Voortvlugtend

<div align="center">

{% include image-resize.html
    path='/assets/images/albums/voortvlugtend-reduced.jpg'
    target='https://buckfeverunderground.bandcamp.com/album/voortvlugtend'
    options='500x500>'
%}

</div>

**Voortvlugtend** is actually an old album recorded back in November 2013, but, it took us some time to get it out and ready! Better late than never, right…

It features the full 5-member band line-up of that era: Gilad Hockman, Jon Savage, Righard Kapp, Toast Coetzer and Stephen Timm.

You can download it from Bandcamp [here](https://buckfeverunderground.bandcamp.com/album/voortvlugtend) or email us on <info@toastcoetzer.com> if you’d like to order a CD-R copy. The album is also available on [Spotify](https://open.spotify.com/artist/64CsQDGZFx0ejzIy8VFaI9), [Apple Music](https://music.apple.com/za/artist/the-buckfever-underground/265957199), [YouTube Music](https://music.youtube.com/playlist?list=OLAK5uy_nErN4c_INcKwAfEwxtjHtrbAFoV-rRAdo), [Deezer](https://www.deezer.com/en/artist/566238) and other streaming and download services.


## Recent posts

{% assign posts = site.posts | sort: 'date' | reverse | slice: 0, 3 %}
{% for post in posts %}
- {{ post.date | date: '%F' }}: [{{ post.title }}]({{ post.url | absolute_url }})
{% endfor %}


<div align="center">

{% include image-resize.html
    path="/assets/images/photos/stellenbosch.jpg"
    target=satelliet_url
    options='740x740>'
%}

<p><i>Stellenbosch show in 2019</i></p>

</div>
