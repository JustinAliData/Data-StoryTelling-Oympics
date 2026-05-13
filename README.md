# 120 Years of the Olympics: A Data Story

> A narrative-driven analysis of the Summer Olympics (1896 to 2016) covering participation, gender representation, and medal outcomes. Built for a non-technical audience: every chart answers a specific question, and every question has a one-line takeaway.

**Stack:** Python · Pandas · NumPy · Matplotlib · Seaborn
**Status:** Completed
**Author:** Justin Ali · [LinkedIn](https://www.linkedin.com/in/justin-ali-data/)

---

## The problem

Olympic data is rich, but most analyses of it are scatter-plot drive-bys: a chart with no claim. The goal here was different. Produce a sequenced data story where each visualization answers a stakeholder-style question, and the analysis reads end to end like a short briefing rather than a notebook of disconnected cells. The intended audience is non-technical, so jargon is replaced with plain-English claims.

## The data

Olympic athlete records from 1896 to 2016, covering athlete demographics, events, and medal outcomes. Roughly 270,000 rows after cleaning.

## Approach

1. **Frame the questions first.** Before writing any code, decide what the audience cares about. Three questions made the cut: how has participation grown, when did gender representation shift, and which sports and nations dominate.
2. **Group-level statistics** — Counts and rates by year, country, sport, and gender using Pandas group-by operations.
3. **Narrative visualizations** — Each chart paired with a one-sentence claim. Matplotlib and Seaborn for the visuals, with deliberate styling choices: consistent color encoding for gender, annotations on inflection points, minimal chart-junk.
4. **Sequence** — Charts ordered so the story builds. Early charts set context, middle charts show the shift, closing charts answer "so what is the takeaway."

## Results

A short, readable data story whose three claims hold up to scrutiny:

- Participation grew slowly until World War II, then expanded sharply after 1960 as more nations sent delegations.
- Women's representation was effectively zero until the 1920s, crossed 10 percent in the 1950s, and approached parity only after 2000.
- Medal concentration is heavy at the top: a handful of countries dominate medal counts across most events, and a few sports concentrate the most medals per athlete.

## What I would do next

- Layer in country-level GDP or population to test whether medal counts can be explained by basic economic factors.
- Animate the gender-representation chart over time. The visual punch is bigger as motion.
- Add a small interactive component (Plotly or Streamlit) so a viewer can filter by country or sport.

## Repo contents

```
.
├── notebooks/
├── data/
└── README.md
```

## How to run

```bash
git clone https://github.com/JustinAliData/olympics-data-storytelling.git
cd olympics-data-storytelling
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Acknowledgments

Built as part of the **Springboard Data Science Career Track**.
