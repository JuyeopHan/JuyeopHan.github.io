---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

You can also find my articles on [my Google Scholar profile](https://scholar.google.com/citations?user=WxQ0kSkAAAAJ).

{% include base_path %}

## Preprints

{% for post in site.publications reversed %}
  {% if post.status == "in review" %}
    {% if post.include_on_website %}
      {% include publication-single.html %}
    {% endif %}
  {% endif %}
{% endfor %}

## Journals

{% for post in site.publications reversed %}
  {% if post.type contains "journal" %}
    {% if post.status == "published" or post.status == "to appear" or post.status == "accepted" %}
      {% if post.include_on_website %}
        {% include publication-single.html %}
      {% endif %}
    {% endif %}
  {% endif %}
{% endfor %}

## Conferences

{% for post in site.publications reversed %}
  {% if post.type contains "conference" %}
    {% if post.status == "published" or post.status == "to appear" or post.status == "accepted" %}
      {% if post.include_on_website %}
        {% include publication-single.html %}
      {% endif %}
    {% endif %}
  {% endif %}
{% endfor %}

## Workshops

{% for post in site.publications reversed %}
  {% if post.type contains "workshop" %}
    {% if post.status == "published" or post.status == "to appear" or post.status == "accepted" %}
      {% if post.include_on_website %}
        {% include publication-single.html %}
      {% endif %}
    {% endif %}
  {% endif %}
{% endfor %}
