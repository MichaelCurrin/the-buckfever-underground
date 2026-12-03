---
title: Contact
permalink: /contact/
---

Get in touch. Send your orders and questions about shows to Toast at <{{ site.email }}> .

## Social media

<style>
    .svg-icon {
        fill: #000;
        /* Align with text. */
        padding: 2px;
    }
</style>

<ul>
{%- if site.facebook_username -%}
    <li>
        <a href="https://facebook.com/{{ site.facebook_username| cgi_escape | escape }}">
            <svg class="svg-icon">
                <use xlink:href="{{ '/assets/minima-social-icons.svg#facebook' | relative_url }}"></use>
            </svg>
            <span>{{ site.facebook_username }}</span>
        </a>
    </li>
{%- endif -%}
{%- if site.instagram_username -%}
    <li>
        <a href="https://instagram.com/{{ site.instagram_username| cgi_escape | escape }}">
            <svg class="svg-icon">
                <use xlink:href="{{ '/assets/minima-social-icons.svg#instagram' | relative_url }}"></use>
            </svg>
            <span>&#64;{{ site.instagram_username }}</span>
        </a>
    </li>
{%- endif -%}
</ul>

{% include image-resize.html
    path="/assets/images/bier en vryheid.jpg"
    alt="Band logo"
    options="300x300>"
%}
