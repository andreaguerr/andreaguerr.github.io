---
layout: page
title: 'Talks & lectures'
eyebrow: 'Seminars, schools & conversations'
intro: 'Selected research talks, lecture courses and interviews, with slides, notes and recordings where available.'
nav: talks
permalink: /talks.html
---

[Slides and videos](#slides-and-videos) · [Talks](#talks) · [Lectures](#lectures) · [Media and interviews](#media-and-interviews)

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


## Talks

### 2026

**From nothing to strings: bootstrapping supergravity amplitudes**<br>
*Theory HEP Seminar, McGill University · 11 November 2026*<br>
[Seminar details](https://www.physics.mcgill.ca/seminars/CHEP_guerrieri.html)

### 2025

**Quantum Gravity S-matrix Bootstrap**<br>
*Quantum Gravity Seminar, Niels Bohr Institute · 26 November 2025*<br>
[Preliminary notes](https://github.com/andreaguerr/andreaguerr-assets/raw/main/talks/Review_Talk_Copenhagen.pdf)

**Eliminating the impossible to find the truth**<br>
*Colloquium, Humboldt University · 21 November 2025*<br>
[Slides](https://github.com/andreaguerr/andreaguerr-assets/raw/main/talks/Humboldt_Colloquium_2025.pdf)

**Maximizing the Interaction Strength**<br>
*Bootstrap 2025*<br>
[Video](https://www.youtube.com/watch?v=gda049SQAho&t=9906s)

**Scattering Amplitudes & Bootstrap Constraints**<br>
*IGST 2025*<br>
[Video](https://www.youtube.com/watch?v=yN3z81oIdeI&t=52s)

### 2022

**Bridging Positivity with the S-matrix Bootstrap**<br>
*Seminar, Centro de Fisica do Porto · 28 October 2022*<br>
[Video](https://www.youtube.com/watch?v=LarkyL8Ml18)

**S-matrix Bootstrap for EFTs**<br>
*Bootstrap 2022*<br>
[Video](https://www.youtube.com/watch?v=Dyhpei4Qz40&t=2641s)

### 2021

**Where is String Theory?**<br>
*Seminar, Leinweber Institute for Theoretical Physics · 29 March 2021*<br>
[Video](https://www.youtube.com/watch?v=SSshuDfjVK0&t=4s)

**Where is String Theory?**<br>
*Seminar, Rencontres · 18 March 2021*<br>
[Video](https://www.youtube.com/watch?v=suj0wxSsNtk&t=1s)

### 2020

**Exploring the Dual S-matrix Bootstrap**<br>
*Bootstrap Zoom Seminar Series · 2020*<br>
[Video](https://www.youtube.com/watch?v=gQfLfMcQjCA&t=1s)

---

## Lectures

### 2026 — TASI

**The S-Matrix Bootstrap and Applications to QCD**<br>
*University of Colorado Boulder · June 2026*<br>
[Lecture materials](https://drive.google.com/drive/folders/1i_YOKjGBaEcQ6ES6Q2e3-_tdwI2T_z1q?usp=share_link) · [Official lecture hub](https://sites.google.com/colorado.edu/tasi-2026-hub/lectures)

<a id="lonti-2025"></a>

### 2025 — LonTI Lecture Series

**Exploring the IR and UV Regimes of QCD**

**LonTI Lecture 1**<br>
External field methods, Goldstone bosons (Weinberg Vol. 2, Chapter 16, 19)<br>
[Video](https://www.youtube.com/watch?v=ClvLQ8RSKg8)

**LonTI Lecture 2**<br>
EFT, pions, nonlinearly realized symmetries<br>
[Video](https://www.youtube.com/watch?v=NTVuanX2ljM&t=1s)

**LonTI Lecture 3**<br>
Operator Product Expansion<br>
[Video](https://www.youtube.com/watch?v=tdKnXcnUw54)

**LonTI Lecture 4**<br>
Bootstrap<br>
[Video](https://www.youtube.com/watch?v=9LwkqkAfPfw&t=1s)

[Full LonTI lecture programme](https://lonti.weebly.com/)

<a id="bootstrap-school-2021"></a>

### 2021 — Bootstrap School

**Numerical S-matrix Bootstrap**

**Lecture 1**<br>
Numerical S-matrix Bootstrap<br>
[Video](https://www.youtube.com/watch?v=LyqSfjBCFTY&t=3965s)

**Lecture 2**<br>
Numerical S-matrix Bootstrap (3+1 dimensions)<br>
[Video](https://www.youtube.com/watch?v=iXfoOtsM_b0&t=3s)

**Lecture 3**<br>
Numerical S-matrix Bootstrap dual problems<br>
[Video](https://www.youtube.com/watch?v=Q2EK5s6D0V8&t=1s)

---

## Media and interviews

### 2022

**Bootstrap in Fisica Teorica**<br>
*Interview in Italian*<br>
[Video](https://www.youtube.com/watch?v=rUVHr485Zms)
