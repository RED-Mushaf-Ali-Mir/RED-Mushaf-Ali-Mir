<div align="center">

<img src="assets/banner.svg" alt="Mushaf Ali Mir. ML Systems, from the OS up." width="100%">

<a href="https://RED-Mushaf-Ali-Mir.github.io"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=githubpages&logoColor=58a6ff" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/mushaf-ali-mir-6a32b6295"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=58a6ff" alt="LinkedIn"></a>
<a href="mailto:mushafalimir49@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=bc8cff" alt="Email"></a>

</div>

## About

I'm a CS student at FAST-NUCES in Karachi. I want to do ML Systems research, the place where operating systems and machine learning meet.

I learn by building things from scratch: a `ptrace`-based process tracer, an autograd engine, a decoder-only transformer. Most of my ML work runs on a laptop CPU with no GPU, so I care about what happens underneath the framework.

<img src="assets/terminal.svg" alt="Terminal: whoami --focus. ML Systems, operating systems, deep learning from first principles. Running on Ubuntu, one laptop CPU, no GPU." width="100%">

## What I'm building now

**[English to Bash](https://github.com/RED-Mushaf-Ali-Mir/English-To-Bash-Commands-Qwen-0.5B-)** · PyTorch, LoRA, Colab T4  
Fine-tuning a 0.5B model to write Linux commands. After one epoch it picks the right command 68.3% of the time, up from 46.3%, but exact matches barely moved. Next: evaluation that runs the commands in a sandbox.

**[Linux face login](https://github.com/RED-Mushaf-Ali-Mir/linux-face-auth)** · Python, OpenCV, C, PAM  
Face verification with YuNet + SFace, plus a from-scratch C PAM module for `sudo`. Next: liveness detection and FAR/FRR evaluation. Experimental, **not for production security**.

## Featured projects

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/RED-Mushaf-Ali-Mir/Custom-Process-Tracer-With-Ptrace-Mtrace-"><img src="assets/shots/mtrace.png" alt="mtrace system call filter menu" width="100%"></a><br><b><a href="https://github.com/RED-Mushaf-Ali-Mir/Custom-Process-Tracer-With-Ptrace-Mtrace-">Mtrace</a></b><br>A mini <code>strace</code> in C with <code>ptrace</code> and an ncurses menu.</td>
<td width="50%" valign="top"><a href="https://github.com/RED-Mushaf-Ali-Mir/second-harvest"><img src="assets/shots/second-harvest.png" alt="Second Harvest home page" width="100%"></a><br><b><a href="https://github.com/RED-Mushaf-Ali-Mir/second-harvest">Second Harvest</a></b><br>A local Gemma model on CPU suggests which leftovers could be grown. Entered in the DEV Hacktoberfest Open-Source AI Challenge.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/RED-Mushaf-Ali-Mir/AHCI-Student-Portal-Face-Recognition"><img src="assets/shots/face-login.png" alt="Face login screen explaining a failed sign-in" width="100%"></a><br><b><a href="https://github.com/RED-Mushaf-Ali-Mir/AHCI-Student-Portal-Face-Recognition">Face login study</a></b><br>Two versions of one face sign-in, to test what helps people recover from a failure.</td>
<td width="50%" valign="top"><a href="https://github.com/RED-Mushaf-Ali-Mir/RED-Track-StudentHub"><img src="assets/shots/redtrack.png" alt="RED-Track home page" width="100%"></a><br><b><a href="https://github.com/RED-Mushaf-Ali-Mir/RED-Track-StudentHub">RED-Track StudentHub</a></b><br>Past papers, teacher reviews and a GPA calculator. React, Express and PostgreSQL.</td>
</tr>
</table>

| Project | What it is |
|---|---|
| **[Software load balancer](https://github.com/RED-Mushaf-Ali-Mir/Software-Load-Balancer-With-Health-Checks)** | Python asyncio proxy with health checks, benchmarked against HAProxy: 1,616 vs 2,015 requests/s with 500 clients. I led a team of three. |
| **[MLP inference study](https://github.com/RED-Mushaf-Ali-Mir/mlp-inference-study)** | Folding BatchNorm into linear layers: about 1.87x faster on CPU at batch size 32, with no changed predictions. |
| **[GPT from scratch](https://github.com/RED-Mushaf-Ali-Mir/Generative-Pre-trained-Transformer-)** | A decoder-only Transformer that writes Shakespeare one character at a time. |
| **[Character language models](https://github.com/RED-Mushaf-Ali-Mir/character-language-models)** | From a bigram model to a WaveNet-style network, one idea at a time. |
| **[Autograd engine](https://github.com/RED-Mushaf-Ali-Mir/Neural_Net_Implementation)** | Backpropagation on single numbers, with a small neural network on top. |
| **[YOLO object detection](https://github.com/RED-Mushaf-Ali-Mir/YOLO-TensorFlow-Object-Detection)** | Score filtering, IoU and non-max suppression on driving footage. |
| **[DistilBERT sentiment analyzer](https://huggingface.co/spaces/RED-MARK)** | Fine-tuned on IMDb, Yelp and SST-2, with a public demo. |

## Latest writing

- [One missing comma, two training runs: what fine-tuning NL2Bash taught me](https://red-mushaf-ali-mir.github.io/posts/nl2bash-two-runs.html)
- [Teaching sudo to recognise my face: writing a PAM module in C](https://red-mushaf-ali-mir.github.io/posts/pam-face-login.html)
- [Building a load balancer from a TCP echo server up](https://red-mushaf-ali-mir.github.io/posts/asyncio-load-balancer.html)

More on my [portfolio](https://red-mushaf-ali-mir.github.io), including what failed.

## Tools I use

<p>
  <img src="https://skillicons.dev/icons?i=c,cpp,py,js,pytorch,tensorflow,opencv&theme=dark" alt="C, C++, Python, JavaScript, PyTorch, TensorFlow, OpenCV"><br>
  <img src="https://skillicons.dev/icons?i=react,nodejs,fastapi,postgres,docker,linux,ubuntu,git&theme=dark" alt="React, Node.js, FastAPI, PostgreSQL, Docker, Linux, Ubuntu, Git">
</p>

Also: Keras, HuggingFace, Oracle 11g, Nginx, HAProxy.

## Learning

- Andrej Karpathy's *Neural Networks: Zero to Hero*, coding along
- Operating systems: OSTEP and the Dinosaur book
- ML systems: mlsysbook.ai
- Reading research papers (just started)

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RED-Mushaf-Ali-Mir/RED-Mushaf-Ali-Mir/output/github-snake-dark.svg">
  <img alt="Contribution graph animated as a snake" src="https://raw.githubusercontent.com/RED-Mushaf-Ali-Mir/RED-Mushaf-Ali-Mir/output/github-snake.svg" width="100%">
</picture>

## Get in touch

I'm open to research and internship conversations. The fastest way is [email](mailto:mushafalimir49@gmail.com) or [LinkedIn](https://www.linkedin.com/in/mushaf-ali-mir-6a32b6295).

<img src="assets/footer.svg" alt="" width="100%">
