<div align="center">

<!-- HEADER BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,50:E040FB,100:00BCD4&height=220&section=header&text=Rudrani%20Mohadikar&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Physicist%20⟡%20Computational%20Scientist%20⟡%20Cosmology%20Enthusiast&descSize=18&descAlignY=55&descAlign=50" width="100%" />

<!-- TYPING SVG -->
<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6C63FF&center=true&vCenter=true&multiline=true&repeat=true&width=700&height=100&lines=🔭+Exploring+the+universe+through+code;🧪+Monte+Carlo+%7C+MPI+%7C+N-Body+Simulations;📊+Data+Analysis+%26+Scientific+Visualization;⚡+Turning+physics+equations+into+Python" alt="Typing SVG" /></a>

</div>

---

## 🌟 About Me

```python
class RudraniMohadikar:
    """A physicist who codes the cosmos."""
    
    def __init__(self):
        self.name        = "Rudrani Mohadikar"
        self.education   = "B.Sc. (Hons) Physics — Hansraj College, University of Delhi"
        self.achievement = "🏅 All India Rank 38 — IIT JAM Physics 2023"
        self.society     = "LUMEN — Physics & Electronics Society, Hansraj College"
        self.languages   = ["Python", "C", "LaTeX"]
        self.interests   = [
            "Computational Physics",
            "Cosmology & Friedmann Equations",
            "Monte Carlo Methods",
            "Parallel Computing (MPI)",
            "N-Body Simulations",
            "Scientific Data Visualization",
        ]
        self.publication = "Cosmological Principle & Friedmann Equations — Phyonics '23 (LUMEN Magazine)"
        self.fun_fact    = "I estimated π to 6 decimal places with 100,000 random darts 🎯"
    
    def say_hi(self):
        print("Thanks for stopping by! Let's explore the universe together 🚀")

me = RudraniMohadikar()
me.say_hi()
```

<div align="center">

> *"The cosmos is within us. We are made of star-stuff."* — Carl Sagan

</div>

---

## 🏅 Achievements & Highlights

<div align="center">

| | Achievement |
|:---:|:---|
| 🥇 | **All India Rank 38** in IIT JAM Physics 2023 — a highly competitive national exam |
| 🎓 | **B.Sc. (Hons) Physics** from **Hansraj College**, University of Delhi |
| 📝 | Published article on **Cosmological Principle & Friedmann Equations** in *Phyonics '23* |
| 🔬 | Active member of **LUMEN** — Physics & Electronics Society of Hansraj College |
| 🤝 | Content Writing Intern at **Pehchaan The Street School** (NGO) |

</div>

---

## 🛠️ Tech Stack & Tools

<div align="center">

<img src="https://skillicons.dev/icons?i=python,c,latex,git,github,linux,vscode&perline=7" />

<br/><br/>

| Domain | Technologies |
|:---:|:---|
| 🐍 **Languages** | Python · C · LaTeX · Bash |
| 📐 **Scientific** | NumPy · SciPy · Matplotlib · Seaborn · Pandas |
| ⚡ **Parallel** | MPI (`mpi4py`) · OpenMPI · MPICH |
| 🔬 **Simulation** | Monte Carlo · Euler Integration · N-Body · LAMMPS |
| 📊 **Analysis** | Signal Processing (Savitzky-Golay) · Optimization (Nelder-Mead, BFGS, CG, Powell, L-BFGS-B) |
| 🛠️ **Tools** | Git · VS Code · Jupyter · Linux |

</div>

---

## 🚀 Featured Project

<div align="center">

[![Computational Physics](https://github-readme-stats.vercel.app/api/pin/?username=rudranimohadikar-star&repo=Computational-Physics&theme=radical&border_color=6C63FF&bg_color=0D1117&title_color=E040FB&icon_color=00BCD4&text_color=C9D1D9)](https://github.com/rudranimohadikar-star/Computational-Physics)

</div>

> A comprehensive collection of **20 Python scripts** from the CP1 (Computational Physics 1) course — covering Monte Carlo methods, parallel MPI computing, N-body gravitational simulations, LAMMPS molecular dynamics analysis, exoplanet transit modeling, and scientific visualization.

### 📂 What's Inside

<details>
<summary>🎲 <b>Monte Carlo & Stochastic Simulations</b></summary>
<br/>

| Script | Description |
|:---|:---|
| `estimate_pi.py` | 🎯 Estimates **π** using Monte Carlo dart-throwing across 5 sample sizes (50 → 100,000), reporting mean, std deviation & absolute error |
| `galton_board.py` | 📊 Simulates a Galton board with **10,000 beads** and 20 rows — watch the binomial → normal distribution emerge! |
| `rw_monte_carlo.py` | 🚶 1D random walk with absorbing boundaries at ±10, computing first-passage times & hitting probabilities for **100,000 walkers** |

</details>

<details>
<summary>⚡ <b>Parallel Computing (MPI)</b></summary>
<br/>

| Script | Description |
|:---|:---|
| `parallel_dot_prod.py` | ➗ Parallel dot product using `Scatter` / `Reduce` for **10M element** arrays |
| `parallel_dot_prod_uneven.py` | 🔢 Handles **uneven** array sizes with `Scatterv` + explicit counts/displacements |
| `parallel_num_Intg.py` | 📐 Parallel numerical integration of 4/(1+x²) ≈ **π** using the midpoint rule |
| `parallel_randomWalk_dataDecomp.py` | 🗺️ Data-decomposed parallel random walk — **1,000 walkers × 100k steps** on a periodic lattice with kymograph |
| `game_of_whispers.py` | 💬 MPI ring-communication demo — a message dictionary circles through all ranks with cooperate/defect choices |

</details>

<details>
<summary>🪐 <b>N-Body Simulations</b></summary>
<br/>

| Script | Description |
|:---|:---|
| `three_body_switchable.py` | 🌍 **Sun–Earth–Moon** stable orbits vs. **3-star chaotic** fly-off — switchable with one variable! Uses Euler integration with dark-background plots |
| `three_body_skeleton.py` | 🏗️ OOP skeleton with `Body` and `Simulation` classes — extensible framework for N-body problems |

</details>

<details>
<summary>📊 <b>Data Analysis & Visualization</b></summary>
<br/>

| Script | Description |
|:---|:---|
| `Exercise1` / `Ex1plot` | 📈 LAMMPS molecular dynamics log parser → Pandas DataFrames → stress–strain curves with rolling averages |
| `Exercise5.py` | 🔭 **Full Exoplanet Kepler-A Mission** (301 lines): transit signal generation, Savitzky-Golay filtering, Kepler's 3rd law verification via log-log fits, **5-method Rosenbrock optimization** comparison, and interactive Matplotlib slider dashboard |
| `templateex4.py` | 🎓 OOP workshop template with guided `YOUR CODE HERE` sections for signal processing & optimization |

</details>

<details>
<summary>⏱️ <b>Performance Benchmarks</b></summary>
<br/>

| Script | Description |
|:---|:---|
| `np_vs_list.py` | 🏎️ NumPy vectorized ops vs. Python list comprehensions on **10⁷ elements** — spoiler: NumPy wins by orders of magnitude! |

</details>

---

## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=rudranimohadikar-star&show_icons=true&theme=radical&border_color=6C63FF&bg_color=0D1117&title_color=E040FB&icon_color=00BCD4&text_color=C9D1D9&count_private=true&include_all_commits=true" height="180" />
&nbsp;&nbsp;
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=rudranimohadikar-star&layout=compact&theme=radical&border_color=6C63FF&bg_color=0D1117&title_color=E040FB&text_color=C9D1D9&langs_count=8" height="180" />

<br/><br/>

<!-- STREAK STATS -->
<img src="https://github-readme-streak-stats.herokuapp.com/?user=rudranimohadikar-star&theme=radical&border=6C63FF&background=0D1117&stroke=6C63FF&ring=E040FB&fire=00BCD4&currStreakLabel=E040FB&sideLabels=C9D1D9&dates=8B949E" />

<br/><br/>

<!-- ACTIVITY GRAPH -->
<img src="https://github-readme-activity-graph.vercel.app/graph?username=rudranimohadikar-star&theme=react-dark&bg_color=0D1117&color=E040FB&line=6C63FF&point=00BCD4&area=true&area_color=6C63FF&hide_border=true" width="95%" />

</div>

---

## 🏆 GitHub Trophies

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=rudranimohadikar-star&theme=radical&no-frame=true&no-bg=true&column=7&margin-w=10" />

</div>

---

## 📚 Publication

<div align="center">

📄 **Cosmological Principle & Friedmann Equations**
<br/>
*Phyonics '23* — Annual Magazine of LUMEN, Hansraj College
<br/><br/>
A deep dive into the homogeneity & isotropy of the universe, the FLRW metric,
<br/>
and Friedmann's equations governing the expansion of the cosmos.

</div>

---

## 🐍 Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rudranimohadikar-star/rudranimohadikar-star/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rudranimohadikar-star/rudranimohadikar-star/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/rudranimohadikar-star/rudranimohadikar-star/output/github-snake-dark.svg" />
</picture>

</div>

---

## 🔗 Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-rudranimohadikar--star-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rudranimohadikar-star)
&nbsp;
[![Gmail](https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rudranimohadikar@gmail.com)

</div>

---

<div align="center">

<img src="https://komarev.com/ghpvc/?username=rudranimohadikar-star&style=for-the-badge&color=6C63FF&label=PROFILE+VIEWS" />

<br/><br/>

**⭐ If you find my projects useful, consider giving them a star!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,50:E040FB,100:00BCD4&height=120&section=footer" width="100%" />

</div>
