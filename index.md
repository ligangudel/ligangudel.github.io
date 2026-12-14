---
layout: default
description: Gang Li works on model post-training for chip design at Architect Labs. His earlier research focused on computer-use agents, multimodal learning, and UI understanding.
---

<section class="intro" id="research">
  <img src="self.jpeg" alt="Gang Li" width="142" height="142">
  <div>
    <h1>Gang Li</h1>
    <p>I'm interested in making models more intelligent through better recipes for data and training. My work spans multimodal understanding, computer-use agents, and, more recently, chip design. I'm currently at <a href="https://architectlabs.com/">Architect Labs</a>, where I focus on LLM post-training for long-horizon agentic tasks. Before that, I worked at Orby AI, Google Research, and DeepMind.</p>
    <nav aria-label="Profile links">
      {% for x in site.nav %}
        <a href="{{ x.link | escape }}">{{ x.name }}</a>
      {% endfor %}
    </nav>
  </div>
</section>

<div id="publications">
  <article id="writing">
    <a class="figure" href="images/rtl.svg"><img src="images/rtl.svg" alt="CVDP pass@1 rose from 48.4% for Kimi-K2.5 to 52.5% before curriculum training and 54.5% after"></a>
    <div>
      <h2><a href="https://architectlabs.com/blog/functional-rtl-generation">Functional RTL generation: A study in curriculum learning and reward shaping with limited data</a></h2>
      <div class="venue">Architect Labs blog · May 12, 2026 <span class="tags">#LLMPostTraining #RLVR #ChipDesign</span></div>
      <p class="finding">We post-trained Kimi-K2.5 for single-turn Verilog generation using reinforcement learning with verifiable rewards (RLVR). A difficulty-based curriculum raised CVDP pass@1 from 52.5% to 54.5%. We’re extending this work to agentic RL, where models use simulator feedback to revise designs over multiple turns.</p>
      <div class="links"><a href="https://architectlabs.com/blog/functional-rtl-generation">Blog post</a></div>
    </div>
  </article>
  <article>
    <a class="figure" href="images/warc.svg"><img src="images/warc.svg" alt="WARC-Bench test pass@1 averaged over three runs for Qwen2.5-VL 72B: 37.3% at baseline, 48.3% after SFT, and 52.3% after agentic RLVR"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2510.09872">WARC-Bench: Web Archive Based Benchmark for GUI Subtask Executions</a></h2>
      <details>
        <summary>Sanjari Srivastava, Gang Li, Cheng Chang et al.</summary>
        Rishu Garg, Manpreet Kaur, Charlene Y. Lee, Yuezhang Li, Yining Mao, Ignacio Cases, Yanan Xie, and Peng Qi
      </details>
      <div class="venue">ICLR 2026 · Orby AI <span class="tags">#AgenticRL #ComputerUse #MultiStep</span></div>
      <p class="finding">We trained web agents to handle multi-step subtasks, such as choosing a date, that recur in long-horizon workflows. On the WARC-Bench test set, Qwen2.5-VL 72B improved from 37.3% at baseline to 48.3% after supervised fine-tuning and 52.3% after reinforcement learning with verifiable rewards.</p>
      <div class="links"><a href="https://arxiv.org/abs/2510.09872">arXiv</a><a href="https://arxiv.org/pdf/2510.09872">PDF</a><a href="https://github.com/sanjari-orb/warc-bench">Code</a></div>
    </div>
  </article>
  <article id="polyskill">
    <a class="figure" href="images/polyskill.png"><img src="images/polyskill.png" alt="Search, cart, and checkout skills shared across three shopping websites"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2510.15863">PolySkill: Learning Generalizable Skills Through Polymorphic Abstraction for Continual Learning</a></h2>
      <p>Simon Yu, Gang Li, Weiyan Shi, and Peng Qi</p>
      <div class="venue">ICLR 2026 <span class="tags">#LLMAgents #SkillLearning #ContinualLearning</span></div>
      <p class="finding">How can an LLM agent reuse a skill across different websites? PolySkill separates the goal, such as adding an item to a cart, from the steps each site requires. Agents reused skills 1.7× as often on previously seen sites.</p>
      <div class="links"><a href="https://arxiv.org/abs/2510.15863">arXiv</a><a href="https://arxiv.org/pdf/2510.15863">PDF</a></div>
    </div>
  </article>
  <article>
    <a class="figure" href="images/feedback.png"><img src="images/feedback.png" alt="RichHF annotation interface showing two pandas on a motorcycle, marked image errors, a prompt mismatch, and human ratings"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2312.10240">Rich Human Feedback for Text-to-Image Generation</a></h2>
      <details>
        <summary>Youwei Liang*, Junfeng He*, Gang Li* et al.</summary>
        Peizhao Li, Arseniy Klimovskiy, Nicholas Carolan, Jiao Sun, Jordi Pont-Tuset, Sarah Young, Feng Yang, Junjie Ke, Krishnamurthy Dj Dvijotham, Katie Collins, Yiwen Luo, Yang Li, Kai J Kohlhoff, Deepak Ramachandran, and Vidhya Navalpakkam
      </details>
      <div class="venue">CVPR 2024 · <span class="award"><svg aria-hidden="true" width="14" height="14" viewBox="0 0 20 20" fill="#b47a0c"><path d="M4 1h12v4c0 4-2 7-5 8v3h3l1 3H5l1-3h3v-3C6 12 4 9 4 5Z"/><path d="M5 4H1c0 4 2 6 6 6m8-6h4c0 4-2 6-6 6" fill="none" stroke="#b47a0c" stroke-width="1.6"/></svg> Best Paper Award</span> · * Co-first authors <span class="tags">#HumanFeedback #DataCuration</span></div>
      <p class="finding">We collected human feedback on 18,000 generated images, marking flawed regions and identifying prompt words the image missed or misrepresented. We trained a multimodal transformer to predict this feedback and used its predictions to select fine-tuning data.</p>
      <div class="links"><a href="https://arxiv.org/abs/2312.10240">arXiv</a><a href="https://arxiv.org/pdf/2312.10240">PDF</a><a href="https://research.google/blog/rich-human-feedback-for-text-to-image-generation/">Google Research Blog</a></div>
    </div>
  </article>
  <article id="uniar">
    <a class="figure" href="images/uniar.png"><img src="images/uniar.png" alt="Attention heatmaps for photographs, webpages, and graphic designs"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2312.10175">UniAR: A Unified Model for Predicting Human Attention and Responses on Visual Content</a></h2>
      <details>
        <summary>Peizhao Li, Junfeng He, Gang Li et al.</summary>
        Rachit Bhargava, Shaolei Shen, Nachiappan Valliappan, Youwei Liang, Hongxiang Gu, Venky Ramachandran, Golnaz Farhadi, Yang Li, Kai J Kohlhoff, and Vidhya Navalpakkam
      </details>
      <div class="venue">NeurIPS 2024 <span class="tags">#PreferenceModeling #Multimodal</span></div>
      <p class="finding">We trained one multimodal transformer to predict where people look and how they rate visual content. UniAR learns from attention maps and subjective ratings across photographs, webpages, and graphic designs.</p>
      <div class="links"><a href="https://arxiv.org/abs/2312.10175">arXiv</a><a href="https://arxiv.org/pdf/2312.10175">PDF</a></div>
    </div>
  </article>
  <article id="macros">
    <a class="figure" href="images/macros.png"><img src="images/macros.png" alt="Mobile interaction traces become labeled sequences of actions that can be replayed"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2310.07023">Automatic Macro Mining from Interaction Traces at Scale</a></h2>
      <p>Forrest Huang, Gang Li, Tao Li, and Yang Li</p>
      <div class="venue">CHI 2024 <span class="tags">#LLMs #MultiStep #ComputerUse</span></div>
      <p class="finding">We used LLMs to extract reusable multi-step actions from mobile interaction traces. Each action sequence comes with a natural language description and can be replayed to automate a task.</p>
      <div class="links"><a href="https://arxiv.org/abs/2310.07023">arXiv</a><a href="https://arxiv.org/pdf/2310.07023">PDF</a></div>
    </div>
  </article>
  <article id="pali-x">
    <a class="figure" href="images/pali-x.svg"><img src="images/pali-x.svg" alt="PaLI-X improved CIDEr from 109.4 to 127.9 on Screen2Words and from 136.7 to 153.2 on Widget-Cap"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2305.18565">PaLI-X: On Scaling up a Multilingual Vision and Language Model</a></h2>
      <p>Xi Chen, Josip Djolonga, Piotr Padlewski, et al. (including Gang Li)</p>
      <div class="venue">arXiv 2023 <span class="tags">#VisionLanguage #MultimodalTraining</span></div>
      <p class="finding">I contributed to UI understanding in PaLI-X. We compared single-task and multitask fine-tuning on two UI tasks — summarizing entire screens on <a href="#screen2words">Screen2Words</a> and captioning individual controls on <a href="#widget">Widget-Cap</a>.</p>
      <div class="links"><a href="https://arxiv.org/abs/2305.18565">arXiv</a><a href="https://arxiv.org/pdf/2305.18565">PDF</a></div>
    </div>
  </article>
  <article>
    <a class="figure" href="images/spotlight.png"><img src="images/spotlight.png" alt="Enlarge mobile screens with highlighted regions and corresponding captions"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2209.14927">Spotlight: Mobile UI Understanding Using Vision-Language Models with a Focus</a></h2>
      <p>Gang Li and Yang Li</p>
      <div class="venue">ICLR 2023 <span class="tags">#VisionLanguage #UIGrounding</span></div>
      <p class="finding">Spotlight uses a screenshot and a bounding box to focus a vision-language model on a specific region. The model can describe individual controls or summarize the whole screen without access to the app’s view hierarchy.</p>
      <div class="links"><a href="https://arxiv.org/abs/2209.14927">arXiv</a><a href="https://arxiv.org/pdf/2209.14927">PDF</a><a href="https://research.google/blog/a-vision-language-approach-for-foundational-ui-understanding/">Google Research Blog</a></div>
    </div>
  </article>
  <article>
    <a class="figure" href="images/conversation.png"><img src="images/conversation.png" alt="Enlarge Gmail screen with four conversational tasks"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2209.08655">Enabling Conversational Interaction with Mobile UI Using Large Language Models</a></h2>
      <p>Bryan Wang, Gang Li, and Yang Li</p>
      <div class="venue">CHI 2023 <span class="tags">#LLMs #FewShotLearning #ComputerUse</span></div>
      <p class="finding">We used few-shot prompting to teach one LLM four mobile UI tasks without task-specific training. The model could answer questions about a screen and map a user’s instruction to the control they needed to select.</p>
      <div class="links"><a href="https://arxiv.org/abs/2209.08655">arXiv</a><a href="https://arxiv.org/pdf/2209.08655">PDF</a><a href="https://research.google/blog/enabling-conversational-interaction-on-mobile-with-llms/">Google Research Blog</a></div>
    </div>
  </article>
  <article id="clay">
    <a class="figure" href="images/clay.png"><img src="images/clay.png" alt="CLAY removes invalid elements from a mobile layout and labels the remaining controls"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2201.04100">Learning to Denoise Raw Mobile UI Layouts for Improving Datasets at Scale</a></h2>
      <p>Gang Li, Gilles Baechler, Manuel Tragut, and Yang Li</p>
      <div class="venue">CHI 2022 <span class="tags">#DataCuration #UIUnderstanding</span></div>
      <p class="finding">We built CLAY to improve training data for UI models at scale. It detects invalid elements in raw mobile layouts and labels the remaining controls by type.</p>
      <div class="links"><a href="https://arxiv.org/abs/2201.04100">arXiv</a><a href="https://arxiv.org/pdf/2201.04100">PDF</a></div>
    </div>
  </article>
  <article id="screen2words">
    <a class="figure" href="images/screen2words.png"><img src="images/screen2words.png" alt="Human and model summaries of a store locator screen"></a>
    <div>
      <h2><a href="https://arxiv.org/abs/2108.03353">Screen2Words: Automatic Mobile UI Summarization with Multimodal Learning</a></h2>
      <p>Bryan Wang, Gang Li, Xin Zhou, Zhourong Chen, Tovi Grossman, and Yang Li</p>
      <div class="venue">UIST 2021 <span class="tags">#MultimodalData #ScreenUnderstanding</span></div>
      <p class="finding">We collected over 112,000 human-written summaries of roughly 22,000 mobile screens. We used this dataset to study how text, pixels, and layout help a model explain what a user can do on a screen.</p>
      <div class="links"><a href="https://arxiv.org/abs/2108.03353">arXiv</a><a href="https://arxiv.org/pdf/2108.03353">PDF</a></div>
    </div>
  </article>
  <article id="widget">
    <a class="figure" href="images/widget.png"><img src="images/widget.png" alt="Music player controls captioned as add a new playlist and play song"></a>
    <div>
      <h2><a href="https://aclanthology.org/2020.emnlp-main.443/">Widget Captioning: Generating Natural Language Description for Mobile User Interface Elements</a></h2>
      <p>Yang Li, Gang Li, Luheng He, Jingjie Zheng, Hong Li, and Zhiwei Guan</p>
      <div class="venue">EMNLP 2020 <span class="tags">#VisionLanguage #Accessibility</span></div>
      <p class="finding">We trained a model to describe what individual controls do using their pixels and the surrounding UI structure. For example, it can infer that a plus icon in a music app means “add a new playlist.”</p>
      <div class="links"><a href="https://aclanthology.org/2020.emnlp-main.443/">ACL Anthology</a><a href="https://aclanthology.org/2020.emnlp-main.443.pdf">PDF</a></div>
    </div>
  </article>
<a href="https://scholar.google.com/citations?user=gmBt9v8AAAAJ&amp;hl=en">Full publication list on Google Scholar</a>
</div>
