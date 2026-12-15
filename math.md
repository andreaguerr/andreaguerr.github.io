---
layout: page
title: 'Math research'
eyebrow: 'Puzzles, groups & graphs'
intro: 'How many moves does the hardest position of a puzzle need? Combinatorics and group theory, done with AI.'
nav: math
permalink: /math.html
---

<h2>Disclosure</h2>

<p>I am a theoretical physicist. I started doing research in mathematics in 2026 because of AI, and because of <a href="https://www.citystgeorges.ac.uk/about/people/academics/fedor-levkovich-maslyuk">Fedor Levkovich-Maslyuk</a>, my colleague at City St George’s, who introduced me to this family of problems and got me hooked on them.</p>

<p>The proofs in the papers on this page were found and written by AI: Claude (Anthropic), working as a lab of agents under my direction. Each paper carries its own provenance statement, which says what was checked and how.</p>

<h2 id="cube">Rubik’s cube and Cayley graphs</h2>

<div class="directions">
<section class="direction direction-top"><div>
<h3>The diameter of the <em>n</em>×<em>n</em>×<em>n</em> Rubik’s cube: exact leading constants</h3>

<p>Andrea Guerrieri<br>
<strong>hexagon:2612.01668 · 2026</strong></p>

<p>The diameter of the <em>n</em>×<em>n</em>×<em>n</em> Rubik’s cube grows as <em>n</em>²/log <em>n</em>, by a theorem of Demaine, Demaine, Eisenstat, Lubiw and Winslow, whose counting argument gives the lower bound with an explicit constant. The paper proves that the correct leading constant is the counting constant. With <em>D</em>(<em>n</em>) the diameter when a move is a quarter turn of one slice, the limit of <em>D</em>(<em>n</em>) ln <em>n</em> / <em>n</em>² is ¼ ln(24!/24⁶) ≈ 8.929 for identical centres and ¼ ln(24!/2) ≈ 13.523 for labelled centres. The two limits have proofs checked in the Lean proof assistant.</p>

<p><a href="https://hexagonmath.org/2612.01668">Read on Hexagon</a> · <a href="/puzzles-and-proofs/">Play the cube</a> · <a href="/puzzles-and-proofs/#learn">Learn the proof in seven levels</a></p>
</div><figure><img src="/assets/images/research/cube-cluster.png" alt="A cube with twelve layers along each edge; one cluster of centre stickers is marked in orange and one slice in blue" loading="lazy"><figcaption>The cube for <em>n</em> = 12. In orange, one cluster: 24 centre stickers, four on each face. In blue, one slice; a move turns it by 90°. Figure 1 of the paper.</figcaption></figure></section>
<section class="direction direction-top"><div>
<h3>The diameter of the <em>n</em>×<em>n</em>×1 Rubik’s Square: the exact leading constant</h3>

<p>Andrea Guerrieri<br>
<strong>hexagon:2612.02165 · 2026</strong></p>

<p>The Rubik’s Square is the <em>n</em>×<em>n</em>×1 version of the Rubik’s cube: its 2<em>n</em> moves are the half turns of one row or of one column. With <em>D</em>(<em>n</em>) the largest number of moves that a position needs, a counting argument of Demaine, Demaine, Eisenstat, Lubiw and Winslow gives a lower bound, and the paper proves that it is the truth to leading order: the limit of <em>D</em>(<em>n</em>) ln <em>n</em> / <em>n</em>² is ¼ ln 6 ≈ 0.4479. The limit has a proof checked in the Lean proof assistant.</p>

<p><a href="https://hexagonmath.org/2612.02165">Read on Hexagon</a> · <a href="/puzzles-and-proofs/#square">Play the square</a> · <a href="/puzzles-and-proofs/#square-learn">Learn the proof</a></p>
</div></section>
</div>

<p><a class="button button-primary" href="/puzzles-and-proofs/">Puzzles and proofs: play the cube <span class="arrow" aria-hidden="true"></span></a></p>

<section class="project-panel cayley-panel" aria-labelledby="cayley-title">
<div class="project-copy">
<p class="eyebrow">An open collaboration</p>
<h2 id="cayley-title">Visit also CayleyPy!</h2>
<p class="project-lead">Graphs with more vertices than a googol, explored with AI.</p>
<p>If you like these puzzles, go and see CayleyPy: an open-source Python library, built by a large open collaboration, that uses machine learning to find short paths and to measure the growth and the diameter of enormous Cayley graphs. Rubik’s cubes are one family among many, and the project has already produced hundreds of new conjectures.</p>
<a class="button button-light" href="https://github.com/cayleypy/cayleypy">Explore CayleyPy <span class="arrow" aria-hidden="true"></span></a>
<p class="cayley-more"><a href="https://cayleypy.github.io/cayleypy-docs/">Documentation</a> · <a href="https://arxiv.org/abs/2509.19162">Their paper on growth and new conjectures</a></p>
</div>
</section>
