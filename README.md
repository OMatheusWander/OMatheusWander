<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:2d3a6e,100:7aa2f7&height=200&section=header&text=Matheus%20Wander&fontSize=60&fontColor=ffffff&fontAlignY=36&desc=Analytics%20Engineer%20%E2%80%A2%20Economist%20%E2%80%A2%20Market%20Intelligence&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Matheus Wander"/>
</p>

<p align="center">
  <a href="https://github.com/OMatheusWander">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=800&color=7AA2F7&center=true&vCenter=true&width=640&lines=Raw+data+%E2%86%92+trusted+models+%E2%86%92+decisions;SQL+%E2%80%A2+Python+%E2%80%A2+Power+BI+semantic+models;BI+as+code%3A+modeled%2C+tested%2C+versioned" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/matheus-wander/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:contato.matheusws@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://instagram.com/omatheuswander"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <img src="https://komarev.com/ghpvc/?username=OMatheusWander&style=for-the-badge&color=7aa2f7&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

---

## 👨‍💻 About me

I'm an **analytics engineer** with an economist's brain. At **[FIESC](https://fiesc.com.br)** (Federation of Industries of Santa Catarina) I work in **market intelligence**, sitting between raw industry data and the people who make decisions with it: I model the data, test it, and ship it as semantic models people can trust.

I treat BI as code. My **Power BI semantic models** live in Git as **TMDL / PBIP** projects, so every measure, relationship and table change is reviewed, diffed and versioned like any other software. Underneath them sit **SQL** transformations, **Python** pipelines and **Databricks**.

I'm also part of the **inaugural Data Science cohort at UFSC** and **President of CALIA**, the program's student association.

- 🔭 **Now:** semantic models and data pipelines for market intelligence at FIESC
- 🧱 **How I build:** SQL + Python on Databricks → Power BI semantic models in TMDL/PBIP → Git reviews
- 🎓 **Background:** B.A. in Economics (UFSC), Data Science at UFSC
- 🏠 **Side quests:** automating operations for short-term rentals (smart locks, guest apps)
- 💬 **Ask me about:** dimensional modeling, DAX, TMDL/PBIP workflows, economic indicators
- ⚡ **Fun fact:** if a task repeats three times, I write a script for it

### 🧾 Code note

```python
from dataclasses import dataclass, field


@dataclass
class MatheusWander:
    role: str = "Analytics Engineer · Market Intelligence @ FIESC"
    location: str = "Florianópolis, SC, Brazil 🏝️"
    education: dict = field(default_factory=lambda: {
        "B.A. Economics": "UFSC",
        "Data Science (inaugural cohort)": "UFSC",
    })
    community: str = "President @ CALIA"
    stack: dict = field(default_factory=lambda: {
        "engineering": ["SQL", "Python", "Databricks", "Git"],
        "semantic_layer": ["Power BI", "DAX", "TMDL", "PBIP"],
        "analysis": ["pandas", "NumPy", "R", "Excel"],
        "build": ["TypeScript", "React", "Docker", "Git"],
    })

    def turn_data_into_decisions(self, raw_data):
        clean = self.transform(raw_data)      # SQL + Python on Databricks
        model = self.semantic_model(clean)    # Power BI, versioned as TMDL
        self.test_and_review(model)           # Git, PRs, data checks
        return self.tell_story(model)         # dashboards people actually open


me = MatheusWander()
print(f"{me.role} | always up to talk data modeling, economics and automation")
```

---

## 🛠️ Tech stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,r,postgres,mysql,ts,react,nodejs,html,css&theme=dark" alt="Languages"/>
  </a>
  <br/>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=docker,git,github,vscode,linux,latex,supabase,vercel,tailwind&theme=dark" alt="Tools"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks"/>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/TMDL%20%2F%20PBIP-2D3A6E?style=for-the-badge&logoColor=white" alt="TMDL / PBIP"/>
  <img src="https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logoColor=black" alt="DAX"/>
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge" alt="Power Query"/>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
</p>

---

## 🚀 Featured work

| Project | What it is | Stack |
| --- | --- | --- |
| [Retail EDA](https://github.com/OMatheusWander/Miniprojeto_MatheusWander_T8) | Data quality diagnosis, cleaning with documented decisions, and purchase behavior analysis of a retail dataset | Python · pandas · Jupyter |
| [Data Science @ UFSC](https://github.com/OMatheusWander/CienciadeDadosUFSC) | Assignments, exercises and class material from the Data Science program | Python · Jupyter |
| [Santander Coders 23.2](https://github.com/OMatheusWander/Coders232) | Data Engineering bootcamp work | Python · Jupyter |
| [Data Science for Economists](https://github.com/OMatheusWander/Cienciadedadosparaeconomistas) | Class material on applying data science to economics | Python · Jupyter |
| [Guest utility dashboard](https://github.com/OMatheusWander/conta-digital-hospede) | Web app where guests log meter readings and follow usage history | TypeScript · React |

---

## 📊 GitHub stats

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=OMatheusWander&show_icons=true&include_all_commits=true&count_private=true&rank_icon=default&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub stats and grade"/>
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=OMatheusWander&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&border_radius=10" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=OMatheusWander&theme=tokyonight&hide_border=true&border_radius=10&date_format=j%20M%5B%20Y%5D" alt="GitHub streak"/>
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=OMatheusWander&theme=tokyo-night&hide_border=true&area=true&radius=10" alt="Contribution graph"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OMatheusWander/OMatheusWander/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OMatheusWander/OMatheusWander/output/github-snake.svg"/>
    <img src="https://raw.githubusercontent.com/OMatheusWander/OMatheusWander/output/github-snake-dark.svg" alt="Snake eating my contributions"/>
  </picture>
</p>

---

<p align="center">
  <i>"In God we trust. All others must bring data."</i> · W. Edwards Deming
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,50:2d3a6e,100:1a1b27&height=120&section=footer" width="100%" alt=""/>
