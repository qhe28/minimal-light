---
layout: homepage
---

## About me

I am a Zelevinsky postdoctoral fellow in the Department of Mathematics at Northeastern University, mentored by [Matan Harel](https://www.ihes.fr/~/harel/).
In May 2026, I received my Ph.D. in Mathematics from Rutgers University–New Brunswick under the advisement of [Ian Jauslin](http://ian.jauslin.org/) and [Joel Lebowitz](https://cmsr.rutgers.edu/people-cmsr/joel-lebowitz).
Previously, I graduated summa cum laude from Colby College with a B.A. in Mathematics and Physics.

## Research interests

Packing problems, statistical physics, and probability theory, with an emphasis on phase transitions in lattice models of solids and liquid crystals

## Blog

[{{ site.blog_description }}]({{ '/blog/' | relative_url }})
{% if site.posts.size > 0 %}
<ul>
{% for post in site.posts limit:3 %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a> · {{ post.date | date: "%b %-d, %Y" }}</li>
{% endfor %}
</ul>
{% endif %}

{% include_relative _includes/gallery.md %}

{% include_relative _includes/preprints.md %}

{% include_relative _includes/publications.md %}

{% include_relative _includes/AIMath.md %}

{% include_relative _includes/teaching.md %}

{% include_relative _includes/talks.md %}
