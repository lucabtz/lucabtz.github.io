---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: page
title: Home
---

<img src="/assets/images/pic.jpg" class="profile-pic u-photo" alt="A photo of me and my wife" />

<p class="p-note">{{ site.description | escape }}</p>

## Contacts
You can also contact me on the following platforms:
- <a href="https://lucabtz.com" class="u-url u-uid">https://lucabtz.com on the web</a>
- <a href="mailto:{{ site.email }}" rel="me" class="u-email">{{ site.email }}</a>
- <a href="https://github.com/{{ site.github_username }}" rel="me" class="u-url">{{ site.github_username }} on GitHub</a>
- <a href="https://bsky.app/profile/lucabtz.com" rel="me atproto" class="u-url">@lucabtz.com on BlueSky</a>
- <a href="https://mathstodon.xyz/@lucabtz" rel="me" class="u-url">@lucabtz@mathstodon.xyz on Mastodon</a>
- lucabtz on Discord
- [Luca Bertozzi on LinkedIn](https://www.linkedin.com/in/luca-bertozzi-47858a180/)

## Latest Blog Posts
{% for post in site.posts limit: 3 %}
- [{{ post.title | escape }}]({{ post.url }})
{% endfor %}
