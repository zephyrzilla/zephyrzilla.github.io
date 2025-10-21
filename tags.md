---
title: "Tags"
---

{%- assign all_tags = site.posts | map: "tags" | join: "," | split: "," | uniq | sort -%}
{%- for tag in all_tags -%}
  {%- if tag != "" -%}
  <h3 id="{{ tag | slugify }}">{{ tag }}</h3>
  <ul class="post-list">
    {%- for post in site.posts -%}
      {%- if post.tags contains tag -%}
      <li>
        <span class="post-date">{{ post.date | date: "%Y-%m-%d" }}</span>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </li>
      {%- endif -%}
    {%- endfor -%}
  </ul>
  {%- endif -%}
{%- endfor -%}

