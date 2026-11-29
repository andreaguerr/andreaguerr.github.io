---
layout: page
title: 'Talks'
eyebrow: 'Conferences & seminars'
intro: 'Research talks and seminars, with slides and recordings where available. Lecture courses are on the Teaching page.'
nav: talks
permalink: /talks.html
---

[Slides and videos](#slides-and-videos) · [All talks and seminars](#talks) · [Lectures](/teaching.html#lectures) · [Media](/media.html)

## Slides and videos

<div class="talk-gallery">
{%- for t in site.data.talk_gallery -%}
<a class="talk-card" href="{{ t.url }}">
<span class="talk-thumb{% unless t.youtube or t.thumb %} talk-thumb-{{ t.type }}{% endunless %}">{%- if t.youtube -%}<img src="https://i.ytimg.com/vi/{{ t.youtube }}/hqdefault.jpg" alt="" loading="lazy">{%- elsif t.thumb -%}<img src="{{ t.thumb | relative_url }}" alt="" loading="lazy">{%- else -%}<span class="talk-thumb-title">{{ t.title }}</span>{%- endif -%}<span class="talk-badge">{% if t.type == 'video' %}▶ Video{% elsif t.type == 'notes' %}Notes{% else %}Slides{% endif %}</span></span>
<span class="talk-meta">{{ t.date }} · {{ t.host }}</span>
<span class="talk-title">{{ t.title }}</span>
<span class="talk-where">{{ t.where }}</span>
</a>
{%- endfor -%}
</div>


## All talks and seminars {#talks}

<p class="tl-intro">Conference talks and seminars, newest first. Buttons lead to slides or recordings where they exist.</p>
<div class="talk-years">
{%- assign years = site.data.talk_list | group_by: "year" -%}
{%- for y in years -%}
{%- if forloop.index <= 3 -%}<h3 class="tl-year">{{ y.name }} <span>{{ y.items | size }}</span></h3>{%- else -%}<details class="tl-fold"><summary><span class="tl-year-inline">{{ y.name }}</span> <span>{{ y.items | size }} talks</span></summary>{%- endif -%}
<ul class="talk-list">
{%- for t in y.items -%}<li><span class="tl-date">{{ t.date }}</span><span class="tl-body"><span class="tl-title">{{ t.title }}</span><span class="tl-where">{{ t.where }} · {{ t.kind }}</span></span><span class="tl-links">{%- for l in t.links -%}<a href="{{ l.url }}">{{ l.label }}</a>{%- endfor -%}</span></li>{%- endfor -%}
</ul>
{%- if forloop.index > 3 -%}</details>{%- endif -%}
{%- endfor -%}
</div>
