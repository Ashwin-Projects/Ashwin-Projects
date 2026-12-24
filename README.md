<h1 align="center">Ashwin Lakshminarasimhan</h1>

<p align="center">CSE undergrad obsessed with finding where vision models break.</p>

<p align="center">
  <a href="https://ashwin-projects.github.io/ashwin/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-4b5563?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/ashwin0024/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-4b5563?style=flat-square"></a>
  <a href="mailto:ashwinlakshminarasimhan46@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-4b5563?style=flat-square"></a>
  <!-- <a href="[GOOGLE SCHOLAR LINK]"><img alt="Google Scholar" src="https://img.shields.io/badge/Google%20Scholar-4b5563?style=flat-square"></a> -->
</p>

## What I do

AI cameras that count people in shops, offices and stations can be fooled by tiny image changes that a person would never notice. They can also get confused by wide-angle "fisheye" lenses that bend the picture. I measure when and why this happens, so that these systems can be made more reliable.

<sub>For specialists: adversarial robustness, distribution shift and reliability of object detectors and vision-language models.</sub>

## Research

| Study | In plain words | Key finding | Links |
|:--|:--|:--|:--|
| **Fisheye distortion and adversarial vulnerability**<br><sub>Pre-registered in git · 772 people · YOLO11n · white-box PGD</sub> | Are people at the edge of a fisheye camera image easier to hide from an AI detector, and is that only because they look smaller? | People near the edge were slightly easier to attack than same-size people at the center. That small gap mixes the lens distortion with the position in the image. Synthetic fisheye images, one detector, one digital attack. | [Paper](https://github.com/Ashwin-Projects/yolo-fisheye-reliability/blob/main/paper/paper.pdf)<br>[Code](https://github.com/Ashwin-Projects/yolo-fisheye-reliability) |
| **Does a person detector know what it misses?**<br><sub>Preliminary · 500 COCO images · YOLO11n</sub> | When image quality drops, does the AI's confidence warn us that it is missing people? | No. Under the worst change tested, it found 6% of people instead of 66%, yet the boxes it did draw stayed mostly correct. A missed person leaves no confidence score to check. One small model, 500 images. | [Report](https://github.com/Ashwin-Projects/yolo11n-detector-reliability/blob/main/report/report.pdf)<br>[Code](https://github.com/Ashwin-Projects/yolo11n-detector-reliability) |
| **Overhead fisheye person detection**<br><sub>200 real WEPDTOF frames · RAPiD vs YOLO11n</sub> | On real ceiling-camera video, does a detector built for fisheye lenses find more people than a general one? | On this sample, yes: 54% of people found versus 19%. It found fewer people near the image edge (83% inner, 42% outer), a descriptive pattern only. Overlap with RAPiD's training footage is not ruled out. | [Report](https://github.com/Ashwin-Projects/yolo-fisheye-reliability/blob/main/report/report.pdf)<br>[Code](https://github.com/Ashwin-Projects/yolo-reliability-shift-attacks/tree/rapid-comparison-protocol) |

<sub>**Pre-registered in git:** the analysis plan and decision rule were committed to my repository as timestamped git commits after an exploratory pilot and before the confirmatory run, not filed with an external registry. **White-box PGD:** a standard attack that uses full knowledge of the model to find small, harmful pixel changes. **YOLO11n:** a small, widely used object detector. **RAPiD:** a detector designed for overhead fisheye cameras. **WEPDTOF:** a public dataset of real overhead fisheye video.</sub>

<p align="center">
  <img src="https://raw.githubusercontent.com/Ashwin-Projects/yolo-fisheye-reliability/main/paper/figures/fig_auc_difference.png" width="600" alt="Left: histogram of per-person differences in attack resistance between the fisheye edge and a same-size centered copy, with the median just below zero. Right: estimates with 95% confidence intervals, all below zero.">
  <br>
  <sub>Fisheye study, 772 people. Bars left of zero mean the person near the image edge was easier to attack than the same-size person at the center. The typical difference is small, and its 95% confidence interval stays below zero.</sub>
</p>

## Next

Typographic and scene-text attacks on vision-language models: AI that reads images can be misled by text written in the scene, such as a sign or a note.

<details>
<summary><b>Other projects</b></summary>
<br>

- **[Prepline](https://github.com/Ashwin-Projects/Prepline):** measures how well a university computer science syllabus covers the topics companies ask about in technical interviews, and lists the gaps to prepare for.
- **[Parsley](https://github.com/Ashwin-Projects/parsley):** turns plain-English instructions into code in a small, formally specified language, and checks its own output instead of asking you to trust it.
- **[ResQLink](https://github.com/Ashwin-Projects/ResQlink):** a database system that matches emergency requests to available resources during floods and cyclones, and re-matches only the affected requests when supplies change.

</details>

<details>
<summary><b>How I work</b></summary>
<br>

- **Design documents before code.** Each study starts with a written plan of the question, method and analysis.
- **Pre-registered confirmatory experiments.** The analysis plan and decision rule are committed as timestamped git commits after any exploratory pilot and before the main run (not an external registry), and pilot results are reported separately.
- **Independent code audits and reproducible results.** Code and papers are audited in separate review sessions (AI-assisted), every problem found is logged, and the reported numbers can be traced to committed result files.

</details>

---

<p align="center">
  Questions about my research? Email me at ashwinlakshminarasimhan46@gmail.com
  <br>
  <a href="https://ashwin-projects.github.io/ashwin/">ashwin-projects.github.io/ashwin</a> · <a href="https://www.linkedin.com/in/ashwin0024/">linkedin.com/in/ashwin0024</a> · <a href="mailto:ashwinlakshminarasimhan46@gmail.com">ashwinlakshminarasimhan46@gmail.com</a>
</p>
