<!-- ───────────── Header ───────────── -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0F172A,100:0E7490&text=Anuruddha%20Saha&fontColor=E2E8F0&fontSize=44&fontAlignY=36&desc=CSE%20undergraduate%20%C2%B7%20Bangla%20speech%20%26%20NLP%20%C2%B7%20interactive%20graphics&descAlignY=58&descSize=16" alt="Anuruddha Saha" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/rwodh">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=620&lines=Studying+how+ASR+errors+affect+Bangla+NLP;Building+ClipSarthi%3A+video+%E2%86%92+transcript+%E2%86%92+insight;Turning+algorithms+into+things+you+can+see;B.Sc.+CSE+%40+RPSU+%C2%B7+expected+2027" alt="Typing introduction" />
  </a>
</p>

<p align="center">
  <a href="https://linkedin.com/in/rwodh"><img src="https://img.shields.io/badge/LinkedIn-0E7490?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:rwodh@hotmail.com"><img src="https://img.shields.io/badge/Email-0E7490?style=flat-square&logo=microsoftoutlook&logoColor=white" alt="Email" /></a>
  <a href="#featured-work"><img src="https://img.shields.io/badge/Live_demos-0E7490?style=flat-square&logo=cloudflarepages&logoColor=white" alt="Live demos" /></a>
</p>

---

### About

I'm a Computer Science and Engineering undergraduate at R. P. Shaha University in Bangladesh (expected graduation 2027). Most of my time right now goes into **ClipSarthi**, where I'm working on a question with messy answers: when speech recognition gets Bangla wrong, how much does that damage the NLP tasks that depend on the transcript?

Outside that, I like making algorithms visible: a continuous cellular automaton in WebGL2, a 3D story world in Three.js, a shortest-path navigator you can watch. I'm working toward graduate study and research in AI, especially language and speech.

- **Researching:** how ASR errors propagate into Bangla NLP. Measured for sentiment and topic classification; now building a multilingual topic model
- **Building:** Map Navigator v2, a step-by-step graph algorithm visualiser in TypeScript
- **Learning:** neural networks, speech models and how to evaluate them honestly

---

### Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/rwodh/ClipSarthi"><img src="assets/clipsarthi.png" alt="ClipSarthi analysis results" /></a>
      <h4>ClipSarthi <sub>· ongoing · app + research</sub></h4>
      <b>The app:</b> turns a video file or YouTube link into a transcript and subtitles. English videos also get a category, sentiment, keywords and a summary. Runs locally on CPU with no API keys. Bangla is experimental: XLS-R speech recognition plus small character-level CNNs for topic and sentiment, which answer "Not sure" when uncertain.
      <br /><br />
      <b>Research so far:</b> five speech models compared on 5,756 read Bangla recordings. Using the model's transcript instead of the true text lowered macro-F1 by 0.022 for sentiment and 0.070 for topic.
      <br /><br />
      <b>In progress:</b> a multilingual topic model (multilingual-e5-small) to replace the current English classifier.
      <br /><br />
      <a href="https://github.com/rwodh/ClipSarthi">Code</a>
      <br /><br />
      <code>Python</code> <code>PyTorch</code> <code>Transformers</code> <code>Whisper</code> <code>Streamlit</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://lenia-lab.pages.dev/"><img src="assets/lenia.png" alt="Lenia explorer with its bilingual guided tour" /></a>
      <h4>Lenia <sub>· complete</sub></h4>
      An interactive explorer for Lenia, a continuous cellular automaton where lifelike organisms emerge from one simple rule. Runs entirely on the GPU in the browser, with a guided tour (English and Bangla) and live measurements of the running world.
      <br /><br />
      <a href="https://lenia-lab.pages.dev/">Live demo</a> · <a href="https://github.com/rwodh/Lenia">Code</a>
      <br /><br />
      <code>JavaScript</code> <code>WebGL2</code> <code>GLSL</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://clockwork-garden.pages.dev/"><img src="assets/clockwork-garden.jpg" alt="The Clockwork Garden" /></a>
      <h4>The Clockwork Garden <sub>· complete</sub></h4>
      A 3D animated story world in the browser. Tiko, a small robot, repairs a windmill, a fountain and a greenhouse, and colour spreads back across a frozen floating island. Story, Explore and Interact modes.
      <br /><br />
      <a href="https://clockwork-garden.pages.dev/">Live demo</a> · <a href="https://github.com/rwodh/clockwork-garden">Code</a>
      <br /><br />
      <code>Three.js</code> <code>GLSL</code> <code>Vite</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/rwodh/map-navigator-cpp"><img src="assets/map-navigator.png" alt="Map Navigator showing a shortest path on a campus map" /></a>
      <h4>Map Navigator <sub>· v1 complete · v2 in progress</sub></h4>
      <b>v1</b> finds and draws shortest paths on small maps with Dijkstra's algorithm (C++17, SFML).
      <b>v2</b> rebuilds it for the web as a teaching tool. Done so far: the graph model, save/load and a canvas graph editor. Planned: pluggable algorithm modules, highlighted pseudocode and live statistics.
      <br /><br />
      <a href="https://github.com/rwodh/map-navigator-cpp">v1 code</a> · <a href="https://github.com/rwodh/map-navigator-web">v2 code</a>
      <br /><br />
      <code>C++</code> <code>SFML</code> <code>TypeScript</code> <code>Vitest</code>
    </td>
  </tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br />

| Project | What it is | Built with |
|---|---|---|
| [Life Constellation](https://github.com/rwodh/Life-Constellation) *(in progress)* | A life drawn as lines of light: each person is a glowing line that joins, crosses and leaves | TypeScript, pnpm monorepo |
| [Tickwick](https://github.com/rwodh/Tickwick) | 2D platformer with a time bubble that freezes platforms; five levels. Built on [CelesteClone](https://github.com/avnishkirnalli/CelesteClone) (Apache 2.0) | C++, OpenGL 4.3, GLSL |
| [Child Safety Monitoring System](https://github.com/rwodh/Child-Safety-Monitoring-System) | ESP32 wearable: GPS, heart rate and temperature, SMS alerts and live MQTT tracking | Arduino, ESP32, SIM800L |
| [Task Manager](https://github.com/rwodh/Java/tree/main/Projects/Task-Manager) | Console task manager with admin and user roles, priorities, due dates and file storage | Java |
| [Taskline](https://github.com/rwodh/taskline) | Colourful command-line to-do list with file storage | Java |

</details>

---

### Tools

**Used in my projects**

<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,c,java,js,ts,php,mysql&theme=dark" alt="Languages: Python, C++, C, Java, JavaScript, TypeScript, PHP, MySQL" /><br />
  <img src="https://skillicons.dev/icons?i=pytorch,sklearn,threejs,vite,html,css,bootstrap&theme=dark" alt="Libraries and frameworks: PyTorch, scikit-learn, Three.js, Vite, HTML, CSS, Bootstrap" /><br />
  <img src="https://skillicons.dev/icons?i=git,github,vscode,cloudflare,nodejs,pnpm,cmake,arduino&theme=dark" alt="Tools: Git, GitHub, VS Code, Cloudflare, Node.js, pnpm, CMake, Arduino" />
</p>

- **AI / NLP / speech** (ClipSarthi): Hugging Face Transformers · Whisper · wav2vec2 (XLS-R) · spaCy · scikit-learn · librosa · jiwer (WER) · pandas · Streamlit · Jupyter
- **Graphics:** WebGL2 · GLSL · Three.js · OpenGL · SFML
- **Engineering:** pytest · Vitest · uv · FFmpeg · Cloudflare Pages
- **Web back end:** PHP · MySQL · Bootstrap (DoorDak, a logistics site with route optimisation; not public yet)

**Currently learning**

- Training and evaluating neural networks for speech and language, honestly: confidence intervals, calibration, error analysis
- Multilingual text embeddings (multilingual-e5) for topic classification, in ClipSarthi's next stage

**Interests:** `Bangla NLP` · `Speech recognition` · `Neural networks` · `Multimodal AI` · `Interactive graphics & simulation` · `HCI`

---

### GitHub at a glance

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=rwodh&show_icons=true&hide_border=true&include_all_commits=true&bg_color=0D1117&title_color=38BDF8&icon_color=38BDF8&text_color=C9D1D9" alt="GitHub stats" />
</p>

<details>
<summary><b>Selected coursework & labs</b>: languages and course labs</summary>
<br />

| Repository | What's inside |
|---|---|
| [C](https://github.com/rwodh/C) | 84 programs: basics through data structures and algorithms |
| [C++](https://github.com/rwodh/Cpp) | OOP, STL, searching, sorting and graph algorithms, geometry tools, Beecrowd solutions |
| [Java](https://github.com/rwodh/Java) | Basics to OOP, exceptions, collections, file handling, plus Task Manager |
| [Python](https://github.com/rwodh/Python) · [Notebooks](https://github.com/rwodh/Python-Notebooks) | AI search, Apriori mining, IHC image segmentation, ML regression, NN data analysis |
| [Computer Graphics](https://github.com/rwodh/Computer-Graphics) | DDA, Bresenham, fills, transformations; OpenGL animation, AR filter, fractals, OBJ viewer ([Windows builds](https://github.com/rwodh/Computer-Graphics/releases/latest)) |
| [Compiler Design Lab](https://github.com/rwodh/Compiler-Design-Lab) | Lexical analysis in C and Lex/Flex |
| [8086 Assembly](https://github.com/rwodh/8086-Assembly) | 16 lab experiments and 17 practice programs |
| [Digital Logic Design Lab](https://github.com/rwodh/Digital-Logic-Design-Lab) | CMOS gates, adders, MUX/DEMUX, latches, flip-flops (DSCH3) |
| [Computer Networks Lab](https://github.com/rwodh/Computer-Networks-Lab) | Cisco Packet Tracer: VLANs, OSPF, BGP |

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rwodh/rwodh/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/rwodh/rwodh/output/github-snake.svg" alt="Contribution snake" width="100%" />
  </picture>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:0F172A,100:0E7490" width="100%" alt="" />
