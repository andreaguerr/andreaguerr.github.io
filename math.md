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

<h3>The diameter of the <em>n</em>×<em>n</em>×<em>n</em> Rubik’s cube: exact leading constants</h3>

<p>Andrea Guerrieri<br>
<strong>hexagon:2612.01668 · 2026</strong></p>

<p>The diameter of the <em>n</em>×<em>n</em>×<em>n</em> Rubik’s cube grows as <em>n</em>²/log <em>n</em>, by a theorem of Demaine, Demaine, Eisenstat, Lubiw and Winslow, whose counting argument gives the lower bound with an explicit constant. The paper proves that the correct leading constant is the counting constant. With <em>D</em>(<em>n</em>) the diameter when a move is a quarter turn of one slice, the limit of <em>D</em>(<em>n</em>) ln <em>n</em> / <em>n</em>² is ¼ ln(24!/24⁶) ≈ 8.929 for identical centres and ¼ ln(24!/2) ≈ 13.523 for labelled centres. The two limits have proofs checked in the Lean proof assistant.</p>

<p><a href="https://hexagonmath.org/2612.01668">Read on Hexagon</a> · <a href="/puzzles-and-proofs/">Play the cube</a> · <a href="/puzzles-and-proofs/#learn">Learn the proof in seven levels</a></p>

<p><a class="button button-primary" href="/puzzles-and-proofs/">Puzzles and proofs: play the cube <span class="arrow" aria-hidden="true"></span></a></p>

<h3>Related work: CayleyPy</h3>

<p>The CayleyPy collaboration studies Cayley graphs of very large groups, and puzzles of this kind, with machine-learning methods, in an open-source library: <a href="https://github.com/cayleypy/cayleypy">code</a> · <a href="https://cayleypy.github.io/cayleypy-docs/">documentation</a>.</p>
