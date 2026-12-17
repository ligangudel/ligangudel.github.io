---
layout: default
description: Gang Li works on model post-training for chip design at Architect Labs. His earlier research focused on computer-use agents, multimodal learning, and UI understanding.
---

<section class="intro" id="research">
  <img src="self.jpeg" alt="Gang Li" width="100" height="100">
  <div>
    <h1>Gang Li</h1>
    <p>I enjoy making models more intelligent through better data and training recipes. My work spans multimodal understanding, computer-use agents, and, more recently, chip design agents. I'm currently at <a href="https://architectlabs.com/">Architect Labs</a>, where I focus on LLM post-training for long-horizon agentic tasks. Before that, I worked at Orby AI (acquired), Google Research, and DeepMind.</p>
    <nav aria-label="Profile links">
      {% for x in site.nav %}
        <a href="{{ x.link | escape }}">{{ x.name }}</a>
      {% endfor %}
    </nav>
  </div>
</section>

<section id="publications">
  <h2>Publication</h2>
  <p>See <a href="https://scholar.google.com/citations?user=gmBt9v8AAAAJ&amp;hl=en">Google Scholar</a> for the full list of publications.</p>

  <article data-tags="#LLMPostTraining #RLVR #ChipDesign" id="writing">
    <a class="figure" href="images/rtl.svg"><img src="images/rtl.svg" alt="CVDP pass@1 rose from 48.4% for Kimi-K2.5 to 52.5% before curriculum training and 54.5% after"></a>
    <div>
      <h3><a href="https://architectlabs.com/blog/functional-rtl-generation">Functional RTL generation: A study in curriculum learning and reward shaping with limited data</a></h3>
      <div class="venue">Architect Labs blog · May 12, 2026</div>
      <div class="links"><a href="https://architectlabs.com/blog/functional-rtl-generation">Blog post</a></div>
      <p class="finding">We post-trained Kimi-K2.5 to generate Verilog using verifiable rewards. Adjusting the mix of easy and hard problems raised CVDP pass@1 from 52.5% to 54.5%.</p>
    </div>
  </article>
  <article data-tags="#AgenticRL #ComputerUse #MultiStep">
    <a class="figure" href="images/warc.svg"><img src="images/warc.svg" alt="WARC-Bench test pass@1 averaged over three runs for Qwen2.5-VL 72B: 37.3% at baseline, 48.3% after SFT, and 52.3% after agentic RLVR"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2510.09872">WARC-Bench: Web Archive Based Benchmark for GUI Subtask Executions</a></h3>
      <details>
        <summary>Sanjari Srivastava, <strong>Gang Li</strong>, Cheng Chang et al.</summary>
        Rishu Garg, Manpreet Kaur, Charlene Y. Lee, Yuezhang Li, Yining Mao, Ignacio Cases, Yanan Xie, and Peng Qi
      </details>
      <div class="venue">ICLR 2026</div>
      <div class="links"><a href="https://arxiv.org/abs/2510.09872">arXiv</a><a href="https://arxiv.org/pdf/2510.09872">PDF</a><a class="github" href="https://github.com/sanjari-orb/warc-bench"><img src="images/github.svg" width="14" height="14" alt="">Code</a></div>
      <p class="finding">We trained web agents on multi-step browser tasks. Qwen2.5-VL 72B improved from 37.3% to 48.3% after supervised fine-tuning and to 52.3% after agentic RL with verifiable rewards.</p>
    </div>
  </article>
  <article data-tags="#LLMAgents #SkillLearning #ContinualLearning" id="polyskill">
    <a class="figure" href="images/polyskill.png"><img src="images/polyskill-preview.png" alt="Search, cart, and checkout skills shared across three shopping websites"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2510.15863">PolySkill: Learning Generalizable Skills Through Polymorphic Abstraction for Continual Learning</a></h3>
      <p>Simon Yu, <strong>Gang Li</strong>, Weiyan Shi, and Peng Qi</p>
      <div class="venue">ICLR 2026</div>
      <div class="links"><a href="https://arxiv.org/abs/2510.15863">arXiv</a><a href="https://arxiv.org/pdf/2510.15863">PDF</a></div>
      <p class="finding">By separating a skill’s goal from the steps each website requires, PolySkill helped agents reuse skills 1.7× as often on familiar sites.</p>
    </div>
  </article>
  <article data-tags="#HumanFeedback #DataCuration">
    <a class="figure" href="images/feedback.png"><img src="images/feedback.png" alt="RichHF annotation interface showing two pandas on a motorcycle, marked image errors, a prompt mismatch, and human ratings"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2312.10240">Rich Human Feedback for Text-to-Image Generation</a></h3>
      <details>
        <summary>Youwei Liang*, Junfeng He*, <strong>Gang Li</strong>* et al.</summary>
        Peizhao Li, Arseniy Klimovskiy, Nicholas Carolan, Jiao Sun, Jordi Pont-Tuset, Sarah Young, Feng Yang, Junjie Ke, Krishnamurthy Dj Dvijotham, Katie Collins, Yiwen Luo, Yang Li, Kai J Kohlhoff, Deepak Ramachandran, and Vidhya Navalpakkam
      </details>
      <div class="venue">CVPR 2024 · <span class="award"><svg aria-hidden="true" width="14" height="14" viewBox="0 0 20 20" fill="#b47a0c"><path d="M4 1h12v4c0 4-2 7-5 8v3h3l1 3H5l1-3h3v-3C6 12 4 9 4 5Z"/><path d="M5 4H1c0 4 2 6 6 6m8-6h4c0 4-2 6-6 6" fill="none" stroke="#b47a0c" stroke-width="1.6"/></svg> Best Paper Award</span> · * Co-first authors</div>
      <div class="links"><a href="https://arxiv.org/abs/2312.10240">arXiv</a><a href="https://arxiv.org/pdf/2312.10240">PDF</a><a href="https://research.google/blog/rich-human-feedback-for-text-to-image-generation/">Google Research Blog</a><a class="github" href="https://github.com/google-research-datasets/richhf-18k"><img src="images/github.svg" width="14" height="14" alt="">Dataset</a></div>
      <p class="finding">We collected detailed feedback on 18,000 generated images and trained a model to flag visual errors and mismatches with the prompt.</p>
    </div>
  </article>
  <article data-tags="#PreferenceModeling #Multimodal" id="uniar">
    <a class="figure" href="images/uniar.png"><img src="images/uniar.png" alt="Attention heatmaps for photographs, webpages, and graphic designs"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2312.10175">UniAR: A Unified Model for Predicting Human Attention and Responses on Visual Content</a></h3>
      <details>
        <summary>Peizhao Li, Junfeng He, <strong>Gang Li</strong> et al.</summary>
        Rachit Bhargava, Shaolei Shen, Nachiappan Valliappan, Youwei Liang, Hongxiang Gu, Venky Ramachandran, Golnaz Farhadi, Yang Li, Kai J Kohlhoff, and Vidhya Navalpakkam
      </details>
      <div class="venue">NeurIPS 2024</div>
      <div class="links"><a href="https://arxiv.org/abs/2312.10175">arXiv</a><a href="https://arxiv.org/pdf/2312.10175">PDF</a></div>
      <p class="finding">UniAR predicts where people look and how they rate photographs, webpages, and graphic designs using a single multimodal transformer.</p>
    </div>
  </article>
  <article data-tags="#LLMs #MultiStep #ComputerUse" id="macros">
    <a class="figure" href="images/macros.png"><img src="images/macros.png" alt="Mobile interaction traces become labeled sequences of actions that can be replayed"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2310.07023">Automatic Macro Mining from Interaction Traces at Scale</a></h3>
      <p>Forrest Huang, <strong>Gang Li</strong>, Tao Li, and Yang Li</p>
      <div class="venue">CHI 2024</div>
      <div class="links"><a href="https://arxiv.org/abs/2310.07023">arXiv</a><a href="https://arxiv.org/pdf/2310.07023">PDF</a></div>
      <p class="finding">We used LLMs to extract over 23,000 reusable macros from 4,189 RICO interaction traces and another 3,389 macros from the Rehearsal dataset.</p>
    </div>
  </article>
  <article data-tags="#VisionLanguage #MultimodalTraining" id="pali-x">
    <a class="figure" href="images/pali-x.svg"><img src="images/pali-x.svg" alt="PaLI-X improved CIDEr from 109.4 to 127.9 on Screen2Words and from 136.7 to 153.2 on Widget-Cap"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2305.18565">PaLI-X: On Scaling up a Multilingual Vision and Language Model</a></h3>
      <p>Xi Chen, Josip Djolonga, Piotr Padlewski, et al. (including <strong>Gang Li</strong>)</p>
      <div class="venue">CVPR 2024</div>
      <div class="links"><a href="https://arxiv.org/abs/2305.18565">arXiv</a><a href="https://openaccess.thecvf.com/content/CVPR2024/papers/Chen_On_Scaling_Up_a_Multilingual_Vision_and_Language_Model_CVPR_2024_paper.pdf">PDF</a></div>
      <p class="finding">My work on PaLI-X focused on UI understanding. We compared single-task and multitask fine-tuning on <a href="#screen2words">Screen2Words</a> and <a href="#widget">Widget-Cap</a>.</p>
    </div>
  </article>
  <article data-tags="#VisionLanguage #UIGrounding">
    <a class="figure" href="images/spotlight.png"><img src="images/spotlight.png" alt="Enlarge mobile screens with highlighted regions and corresponding captions"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2209.14927">Spotlight: Mobile UI Understanding Using Vision-Language Models with a Focus</a></h3>
      <p><strong>Gang Li</strong> and Yang Li</p>
      <div class="venue">ICLR 2023</div>
      <div class="links"><a href="https://arxiv.org/abs/2209.14927">arXiv</a><a href="https://arxiv.org/pdf/2209.14927">PDF</a><a href="https://research.google/blog/a-vision-language-approach-for-foundational-ui-understanding/">Google Research Blog</a></div>
      <p class="finding">We developed Spotlight, one of the first foundation models for mobile UI understanding. Using just a screenshot and a bounding box, it can describe individual controls or summarize an entire screen.</p>
    </div>
  </article>
  <article data-tags="#LLMs #FewShotLearning #ComputerUse">
    <a class="figure" href="images/conversation.png"><img src="images/conversation.png" alt="Enlarge Gmail screen with four conversational tasks"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2209.08655">Enabling Conversational Interaction with Mobile UI Using Large Language Models</a></h3>
      <p>Bryan Wang, <strong>Gang Li</strong>, and Yang Li</p>
      <div class="venue">CHI 2023</div>
      <div class="links"><a href="https://arxiv.org/abs/2209.08655">arXiv</a><a href="https://arxiv.org/pdf/2209.08655">PDF</a><a href="https://research.google/blog/enabling-conversational-interaction-on-mobile-with-llms/">Google Research Blog</a></div>
      <p class="finding">With a few examples, one LLM could handle four mobile UI tasks, including answering questions about a screen and mapping instructions to actions.</p>
    </div>
  </article>
  <article data-tags="#DataCuration #UIUnderstanding" id="clay">
    <a class="figure" href="images/clay.png"><img src="images/clay.png" alt="CLAY removes invalid elements from a mobile layout and labels the remaining controls"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2201.04100">Learning to Denoise Raw Mobile UI Layouts for Improving Datasets at Scale</a></h3>
      <p><strong>Gang Li</strong>, Gilles Baechler, Manuel Tragut, and Yang Li</p>
      <div class="venue">CHI 2022</div>
      <div class="links"><a href="https://arxiv.org/abs/2201.04100">arXiv</a><a href="https://arxiv.org/pdf/2201.04100">PDF</a><a class="github" href="https://github.com/google-research-datasets/clay"><img src="images/github.svg" width="14" height="14" alt="">Dataset</a></div>
      <p class="finding">We built CLAY to clean mobile UI layouts and classify controls using a dataset of 59,555 human-labeled screens with over 1.36 million UI elements.</p>
    </div>
  </article>
  <article data-tags="#MultimodalData #ScreenUnderstanding" id="screen2words">
    <a class="figure" href="images/screen2words.png"><img src="images/screen2words.png" alt="Human and model summaries of a store locator screen"></a>
    <div>
      <h3><a href="https://arxiv.org/abs/2108.03353">Screen2Words: Automatic Mobile UI Summarization with Multimodal Learning</a></h3>
      <p>Bryan Wang, <strong>Gang Li</strong>, Xin Zhou, Zhourong Chen, Tovi Grossman, and Yang Li</p>
      <div class="venue">UIST 2021</div>
      <div class="links"><a href="https://arxiv.org/abs/2108.03353">arXiv</a><a href="https://arxiv.org/pdf/2108.03353">PDF</a><a class="github" href="https://github.com/google-research-datasets/screen2words"><img src="images/github.svg" width="14" height="14" alt="">Dataset</a></div>
      <p class="finding">We collected over 112,000 human summaries of roughly 22,000 mobile screens to study how models use text, images, and layout to explain what a screen does.</p>
    </div>
  </article>
  <article data-tags="#VisionLanguage #Accessibility" id="widget">
    <a class="figure" href="images/widget.png"><img src="images/widget.png" alt="Music player controls captioned as add a new playlist and play song"></a>
    <div>
      <h3><a href="https://aclanthology.org/2020.emnlp-main.443/">Widget Captioning: Generating Natural Language Description for Mobile User Interface Elements</a></h3>
      <p>Yang Li*, <strong>Gang Li</strong>*, Luheng He, Jingjie Zheng, Hong Li, and Zhiwei Guan</p>
      <div class="venue">EMNLP 2020 · * Co-first authors</div>
      <div class="links"><a href="https://aclanthology.org/2020.emnlp-main.443/">ACL Anthology</a><a href="https://aclanthology.org/2020.emnlp-main.443.pdf">PDF</a><a class="github" href="https://github.com/google-research-datasets/widget-caption"><img src="images/github.svg" width="14" height="14" alt="">Dataset</a></div>
      <p class="finding">We collected 162,859 human-written captions for 61,285 UI elements and combined image pixels with UI structure to predict what each control does.</p>
    </div>
  </article>
</section>
