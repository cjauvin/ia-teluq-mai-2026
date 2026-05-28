---
marp: true
theme: default
paginate: true
math: katex
header: 'Conception avec l''IA · TÉLUQ · mai 2026'
style: |
  section {
    font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    background: #0d1117;
    color: #e6edf3;
    overflow: hidden;
    padding-bottom: 90px;
  }
  section h1, section h2, section h3 {
    color: #f0f6fc;
  }
  section h1 { font-size: 1.6em; margin-top: 0; margin-bottom: 0.4em; line-height: 1.2; }
  section h2 { font-size: 1.2em; }
  section a { color: #58a6ff; }
  section strong { color: #ffffff; }
  header, footer { color: #8b949e; }
  section::after { color: #8b949e; }
  section.title h1 {
    font-size: 2.4em;
    line-height: 1.15;
  }
  section.title h2 {
    color: #8b949e;
    font-weight: 400;
    font-style: italic;
  }
  .transcript {
    background: #161b22;
    border-left: 4px solid #30363d;
    padding: 0.6em 1em;
    font-family: 'Menlo', 'Monaco', monospace;
    font-size: 0.7em;
    line-height: 1.5;
    color: #c9d1d9;
  }
  .transcript .user { color: #58a6ff; font-weight: 600; }
  .transcript .ai { color: #d2a8ff; font-weight: 600; }
  .small { font-size: 0.75em; color: #8b949e; }
  code { background: #161b22; color: #c9d1d9; padding: 0.1em 0.3em; border-radius: 3px; }
  pre {
    background: #161b22;
    border: 1px solid #30363d;
    border-radius: 6px;
    padding: 0.6em 1em;
    font-size: 0.55em;
    line-height: 1.4;
    overflow-x: auto;
  }
  pre code { background: transparent; color: #c9d1d9; padding: 0; border-radius: 0; }
  .shadow-img img { border-radius: 4px; box-shadow: 0 4px 16px rgba(0,0,0,0.5); }
  .qr-img img { background: white; padding: 10px; border-radius: 4px; }
---

<!-- _class: title -->

# Une année avec l'IA à la TÉLUQ
## Récit d'un professeur de pratique qui expérimente

Christian Jauvin · TÉLUQ · mai 2026

---

# Mes outils de base pour cette présentation

<br>

`Marp` est un outil qui permet de faire des présentations HTML à partir de
fichiers Markdown.

`Claude Code` est un outil de développement agentique.

---

<div style="text-align: center;">

![w:900](images/workspace.png)

</div>

<p class="small" style="text-align: center;">tmux split — <code>claude code</code> dans un pane, <code>emacs</code> dans l'autre</p>

---

<div class="transcript">

<span class="user">moi —</span> J'ai une présentation à faire sur le sujet de l'IA en éducation, à l'université TÉLUQ. J'aimerais brainstormer avec toi pour construire interactivement la présentation. (...) j'ai eu l'idée qu'il serait peut-être amusant de commencer la présentation de manière "récursive", en expliquant et racontant comment j'ai utilisé l'IA (donc ce que je fais en ce moment même) pour transcender le syndrome de la page blanche.

<br>

<span class="ai">Claude —</span> L'idée récursive est forte : elle est honnête, démontre concrètement un usage de l'IA, et désarme le public en montrant que même celui qui présente sur l'IA a eu besoin d'aide pour démarrer. Le risque c'est que ça paraisse gimmick si on en fait trop (...)

</div>

<p class="small">↑ extrait de la conversation qui a produit ces slides</p>

---

# Comment capturer la séance de conception

→ [`claude-code-transcripts`](https://github.com/simonw/claude-code-transcripts) *(Simon Willison)*

<p class="small">Convertit une session Claude Code (fichier JSONL dans <code>~/.claude/projects/</code>) en HTML paginé, lisible, mobile-friendly.</p>

<br>

Lancé en une ligne :

```
uvx claude-code-transcripts json ~/.claude/projects/.../session.jsonl -o ./transcript
```

---

# Le résultat

<div style="display: flex; gap: 1.5em; align-items: center; justify-content: center; margin-top: 0.3em;">

<div class="shadow-img" style="text-align: center;">

![h:460](images/transcript-index.png)

</div>

<!--
<div class="qr-img" style="text-align: center;">

![h:200](images/transcript-qr.png)

<p class="small" style="margin-top: 0.6em;">scan ou clic →<br><a href="https://gisthost.github.io/?ab68f627230d6517433eeb982a0b25d5/index.html">la conversation complète</a></p>

</div>
-->

</div>

---

# Du temps de ma maîtrise

À l'UdeM, il y a 25 ans environ, les **modèles de langage** étaient :

$$P(w_n \mid w_1, \ldots, w_{n-1}) \approx P(w_n \mid w_{n-N+1}, \ldots, w_{n-1})$$

— concrètement, **de grosses tables de fréquences** :

```
  wₙ₋₁        wₙ               freq
  ─────────   ─────────     ───────
  de          la              28 401
  le          chien            1 283
  on          a               12 876
  la          maîtrise            47
  …           …                   …
```

<p class="small">n-grammes, lissage de Laplace ou Kneser-Ney. Pas de réseaux de neurones, en pratique.</p>

---

# Par la suite..

J'ai eu une carrière d'**informaticien généraliste** (développement web · science des données · SIG ·  jeux vidéos · DevOps · freelancing)

<p class="small">De l'IA, mais au sens classique — pré-ChatGPT, pré-agentique.</p>

---

# Et il y a un an...

j'atterris à la **TÉLUQ** en tant que professeur de pratique.

Première mission : créer le cours **INF 1901 — Introduction à l'IA** pour le **programme court d'IA en entreprises**.

---

# Le défi

<div style="display: flex; gap: 0.5em; align-items: center; justify-content: center; margin-top: 0.4em;">

<div style="flex: 1; text-align: center;">

![h:170](images/program.jpg)

<p class="small" style="margin-top: 0.4em;">Programmation classique<br><em>(et IA « classique »)</em></p>

</div>

<div style="flex: 0 0 auto; font-size: 2.5em; color: #58a6ff;">→</div>

<div style="flex: 1; text-align: center;">

![h:170](images/linear-regression.png)

<p class="small" style="margin-top: 0.4em;">Apprentissage automatique<br>(machine learning)</p>

</div>

<div style="flex: 0 0 auto; font-size: 2.5em; color: #58a6ff;">→</div>

<div style="flex: 1; text-align: center;">

![h:170](images/chatgpt.webp)

<p class="small" style="margin-top: 0.4em;">ChatGPT/ LLMs<br>(GenAI)</p>

</div>

</div>

Tenter de faire comprendre l'évolution et les relations de ces trois domaines, sans faire intervenir des concepts poussés de programmation et de mathématique !

---

# Premières expérimentations avec l'IA : conception d'applets interactives

<div style="text-align: center;">

![h:380](images/knn-applet.png)

</div>

<p class="small" style="text-align: center;">exemple — l'algorithme du <strong>k-NN</strong> (k plus proches voisins)</p>

---

# Une communauté en ligne pour le cours avec Discord

<div style="text-align: center;">

![h:400](images/discord-1901.png)

</div>

---

# Application d'annotation pour les travaux notés

<div style="display: flex; gap: 1em; align-items: center; justify-content: center; margin-top: 0.4em;">

<div style="text-align: center;">

![h:380](images/encre-rouge.png)

</div>

<div style="text-align: center;">

![h:380](images/encre-rouge-annotated.png)

</div>

</div>

---

# Extension Chrome pour faciliter encore plus le travail

<div style="text-align: center;">

![h:400](images/encre-rouge-chrome-ext.png)

</div>

---

# Application pour les plans de travail pour les profs  (avec Daniel Lemire)

<div style="display: flex; gap: 1em; align-items: center; justify-content: center; margin-top: 0.4em;">

<div style="text-align: center;">

![h:380](images/pdt1.png)

</div>

<div style="text-align: center;">

![h:380](images/pdt2.png)

</div>

</div>


