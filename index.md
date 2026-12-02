---
layout: home
title: The Buckfever Underground
---

{% capture satelliet_url %}
    {% link _music/satelliet/index.md %}
{% endcapture %}

{% capture last_days_url %}
    {% link _music/last-days-of-beautiful/index.md %}
{% endcapture %}

{% capture voortvlugtend_url %}
    {% link _music/voortvlugtend/index.md %}
{% endcapture %}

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
    path='assets/images/albums/Liewe Heiden cover.jpeg'
    target='https://buckfeverunderground.bandcamp.com/album/liewe-heiden'
    options='500x500>'
%}

</div>

You can listen and download our 2026 album on bandcamp [here](https://buckfeverunderground.bandcamp.com/album/liewe-heiden).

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
