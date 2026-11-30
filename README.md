==================================================
FILE 1: README.md   (paste only this part into README.md)
==================================================

<div align="center">

<img src="assets/banner.png" alt="Karthikeyan K. — digital binary portrait" width="100%">

<img src="assets/matrix-rain.gif" alt="" width="100%">

# Karthikeyan K.

**MCA Graduate · Aspiring Software Developer**

Python · Backend Engineering · AI-Powered Applications

<a href="https://github.com/karthikkeyan46"><img src="https://img.shields.io/badge/GitHub-karthikkeyan46-0A0F1E?style=for-the-badge&logo=github&logoColor=00E5FF" alt="GitHub"></a>
<a href="https://linkedin.com/in/karthikkeyan-k-he-him"><img src="https://img.shields.io/badge/LinkedIn-Karthikeyan%20K-0A0F1E?style=for-the-badge&logo=linkedin&logoColor=00B4FF" alt="LinkedIn"></a>

</div>

---

## About Me

I'm an MCA graduate working toward a career in software development. I'm interested in Python development, backend engineering and AI-powered applications. Right now I'm focused on building projects, strengthening my fundamentals and improving my development skills with each one.

---

## Tech Stack

<div align="center">

<img src="https://img.shields.io/badge/Python-0A0F1E?style=for-the-badge&logo=python&logoColor=00E5FF" alt="Python">
<img src="https://img.shields.io/badge/SQL-0A0F1E?style=for-the-badge&logoColor=00E5FF" alt="SQL">
<img src="https://img.shields.io/badge/SQLite-0A0F1E?style=for-the-badge&logo=sqlite&logoColor=00B4FF" alt="SQLite">
<img src="https://img.shields.io/badge/Git-0A0F1E?style=for-the-badge&logo=git&logoColor=00E5FF" alt="Git">
<img src="https://img.shields.io/badge/GitHub-0A0F1E?style=for-the-badge&logo=github&logoColor=00B4FF" alt="GitHub">
<img src="https://img.shields.io/badge/VS%20Code-0A0F1E?style=for-the-badge&logoColor=00E5FF" alt="VS Code">
<img src="https://img.shields.io/badge/Linux-0A0F1E?style=for-the-badge&logo=linux&logoColor=00B4FF" alt="Linux">

</div>

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### [HireRank](https://github.com/karthikkeyan46/hire_rank)
**AI-Powered Smart Hiring System**

A hiring-oriented desktop application for resume analysis. It evaluates resumes against a job description and supports a candidate ranking workflow.

**Built with:** Python · Tkinter / CustomTkinter · SQLite · PyMuPDF · TF-IDF · Cosine Similarity

[View repository →](https://github.com/karthikkeyan46/hire_rank)

</td>
<td width="50%" valign="top">

### [ALLJOBS AI](https://github.com/karthikkeyan46/ALLJOBS-AI)
**Unified Job Discovery Extension**

A browser extension designed to bring job opportunities from multiple sources into one place.

**Status:** Currently under development

[View repository →](https://github.com/karthikkeyan46/ALLJOBS-AI)

</td>
</tr>
</table>

---

## Currently Learning

- Python development
- Backend engineering
- REST APIs
- Database concepts
- Software development
- Problem-solving

---

## GitHub Statistics

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=karthikkeyan46&show_icons=true&hide_border=false&bg_color=0A0F1E&title_color=00E5FF&icon_color=00B4FF&text_color=C9D1D9&border_color=0D2A4A" alt="GitHub Stats">
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=karthikkeyan46&layout=compact&bg_color=0A0F1E&title_color=00E5FF&text_color=C9D1D9&border_color=0D2A4A" alt="Top Languages">

<img src="https://streak-stats.demolab.com/?user=karthikkeyan46&background=0A0F1E&border=0D2A4A&ring=00E5FF&fire=00B4FF&currStreakNum=00E5FF&sideNums=C9D1D9&currStreakLabel=00B4FF&sideLabels=C9D1D9&dates=6B7280" alt="GitHub Streak">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=karthikkeyan46&bg_color=0A0F1E&color=00E5FF&line=00B4FF&point=FFFFFF&area=true&area_color=00B4FF&hide_border=true" alt="Contribution Graph" width="100%">

</div>

---

## Connect With Me

<div align="center">

<a href="https://github.com/karthikkeyan46"><img src="https://img.shields.io/badge/GitHub-karthikkeyan46-0A0F1E?style=for-the-badge&logo=github&logoColor=00E5FF" alt="GitHub"></a>
<a href="https://linkedin.com/in/karthikkeyan-k-he-him"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A0F1E?style=for-the-badge&logo=linkedin&logoColor=00B4FF" alt="LinkedIn"></a>

<br><br>

<img src="assets/matrix-rain.gif" alt="" width="100%">

</div>


==================================================
FILE 2: scripts/make_rain.py   (generates the rain GIF)
Requires: pip install pillow
==================================================

import random
from PIL import Image, ImageDraw, ImageFont

W, H, CELL = 1000, 110, 14
FRAMES, BG = 48, (6, 10, 20)
random.seed(46)

try:
    font = ImageFont.truetype("DejaVuSansMono.ttf", 12)
except OSError:
    font = ImageFont.load_default()

cols = W // CELL
rows = H // CELL + 1
speeds = [random.choice([1, 1, 2]) for _ in range(cols)]
offsets = [random.randint(0, rows * 2) for _ in range(cols)]
tails = [random.randint(5, 9) for _ in range(cols)]
glyphs = [[random.choice("01") for _ in range(rows * 3)] for _ in range(cols)]

frames = []
for f in range(FRAMES):
    img = Image.new("RGB", (W, H), BG)
    d = ImageDraw.Draw(img)
    for c in range(cols):
        head = (offsets[c] + f * speeds[c]) % (rows + tails[c] + 4)
        for t in range(tails[c]):
            r = head - t
            if 0 <= r < rows:
                k = 1 - t / tails[c]
                color = (int(180 * k + 20), int(240 * k), 255) if t == 0 else (0, int(190 * k), int(255 * k))
                if t > 0 and k < 0.15:
                    continue
                d.text((c * CELL, r * CELL), glyphs[c][r + f % 3], font=font, fill=color)
    frames.append(img)

frames[0].save("assets/matrix-rain.gif", save_all=True, append_images=frames[1:],
               duration=90, loop=0, optimize=True)
print("Saved assets/matrix-rain.gif")


==================================================
FOLDER STRUCTURE
==================================================

karthikkeyan46/              (repository name = your username)
├── README.md
├── assets/
│   ├── banner.png           (your uploaded binary portrait)
│   └── matrix-rain.gif      (generated by the script)
└── scripts/
    └── make_rain.py


==================================================
UPLOAD STEPS
==================================================

1. Create a public repo named exactly: karthikkeyan46 (tick "Add a README").
2. git clone https://github.com/karthikkeyan46/karthikkeyan46.git
3. cd karthikkeyan46, then create the folders: assets and scripts
4. Save your portrait image as assets/banner.png
5. Save FILE 2 as scripts/make_rain.py
6. Run: python scripts/make_rain.py   (from the repo root)
7. Replace README.md with FILE 1.
8. git add .
   git commit -m "Add profile README"
   git push
9. Open github.com/karthikkeyan46 and hard-refresh.

On a phone: use "Add file → Upload files" in the browser, and type
assets/ in the filename box to create the folder.
