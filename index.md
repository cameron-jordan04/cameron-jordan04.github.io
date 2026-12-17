---
layout: default
title: Home
---

<div class="row">
  <div class="col-sidebar">
    <img src="/profile.jpg" alt="Profile photo" class="profile-photo">
    <h2>{{ site.author.name }}</h2>
    <p><em>{{ site.author.title }}</em><br>
    {{ site.author.affiliation }}</p>
    <div class="contact-info">
      <p>{{ site.author.email }}</p>
      <div class="social-links">
        {% if site.author.cv %}
            <a href="files/{{ site.author.cv }}.pdf" class="cv-link" aria-label="CV (PDF)"><b>CV</b></a>
        {% endif %}
        {% if site.author.substack %}
            <a href="https://{{ site.author.substack }}.substack.com" target="_blank" aria-label="Substack">
            <i class="si si-substack"></i>
            </a>
        {% endif %}
        {% if site.author.github %}
            <a href="https://github.com/{{ site.author.github }}" target="_blank" aria-label="GitHub">
            <i class="fab fa-github"></i>
            </a>
        {% endif %}
        {% if site.author.linkedin %}
            <a href="https://linkedin.com/in/{{ site.author.linkedin }}" target="_blank" aria-label="LinkedIn">
            <i class="fab fa-linkedin"></i>
            </a>
        {% endif %}
        <!-- {% if site.author.google_scholar %}
            <a href="https://scholar.google.com/citations?user={{ site.author.google_scholar }}">Google Scholar</a>
        {% endif %} -->
      </div>
    </div>
  </div>

  <div class="col-main">
    <h2>Hi, I'm Cameron!</h2>
    <p>I am an M.S. student (expected 2027) in the Department of Electrical Engineering and Computer Science (EECS), at the University of California, Berkeley. I am fortunate to be advised by Dr. Alane Suhr in the NLP Group at the Berkeley AI Research Lab (BAIR); my current research focuses on <strong>formal symbolic representations and models of language</strong>. I am generally interested in technical research at the intersection of <strong>computational models of human behavior, cognition and language use</strong>, and <strong>theoretical AI alignment</strong>.</p>
    <p>I strongly believe that the current methodology for developing artificial intelligence is untenable, and may pose catastrophic risks to humanity in the near future. As such, I am passionate about the possibility of pacing AI progress, and in particular, the curtailing of recursive self improvement (RSI). I am also on the board of the <a href="https://berkeleyaisafety.com">Berkeley AI Safety Student Initiative</a>.</p>
    <p> I recieved my B.S. in EECS with High Honors from UC Berkeley in 2025. As an undergraduate, I was fortunate to have participated in several research projects; first in the field of computational neuroscience advised by Dr. Albert Qu, where I researched decision making under uncertainty in rodents using recurrent mixture density networks, and later in the NLP group advised by Dr. Suhr, where I worked on task decomposition and recursive reasoning in large language models.</p>
    <h2>News</h2>
    <ul>
      <li><strong>October 2026:</strong> I attended the <a href="https://longitudepolicy.org">Longitude Intensive</a> in Washington DC, as a member of the first cohort. You can read about what I learned at Longitude in my Substack article, <a href="https://cameronsjordan.substack.com/p/ai-policy-in-washington-dc">AI Policy in Washington DC</a>.</li>
      <li><strong>September 2026:</strong> I joined <a href="https://sparai.org">SPAR</a> (Supervised Program for Alignment Research) as a mentee, working with Markov Grey on <i>Distilling the Technical AI Safety Literature and Co-Authoring the <a href="https://ai-safety-atlas.com">AI Safety Atlas</a></i>.</li>
      <li><strong>June 2026:</strong> I attended the 10th Annual <a href="https://workshop.humancompatible.ai">CHAI workshop</a> at Asilomar, and presented preliminary work on Linguistic Assistance Games [<a href="files/Linguistic_Assistance_Games_CHAI_poster.pdf">Poster</a>].</li>
    </ul>
  </div>
</div>