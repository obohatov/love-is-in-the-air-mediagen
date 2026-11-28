# Love Is in the Air: a multilingual illustrated storybook pipeline

A personal project built during [Production AI Agents for Generative Media](https://github.com/DataTalksClub/production-ai-agents-for-media-generation) (DataTalks.Club × Nebius, 2026 cohort).

This project adapts the original stage play *«І у повітрі летить любов»* (*Love Is in the Air*) by Sofiia Bohatova, a Ukrainian playwright based in Brussels, into a multilingual illustrated storybook with animated scenes. The adaptation is being developed as an educational project exploring AI-assisted visual storytelling.

On Christmas Eve, 15-year-old violinist Olesya runs away from home to the railway station. A painted boy with a bouquet climbs out of a graffiti wall and, through windows drawn in the air, shows her the people she is running from.

The goal is a pipeline that turns the play into an illustrated storybook: one consistent pair of heroes across every page, narration in French, Dutch and English, and a few animated pages, with a known cost per page and a judge that checks quality.

## Progress

| Stage | What it adds | Status |
|---|---|---|
| Homework 1 | 10 illustrations of the heroes on Sana, cost per asset, breakeven vs API | in progress |
| Homework 2 | An agent that animates one key scene, with a judge loop and a trace | planned |
| Homework 3 | Batch generation at scale on spot GPUs, resume after a kill | planned |
| Capstone | The full storybook: 100 pages, FR/NL/EN narration, 10 animated pages, evals, SLO | planned |

## Homework 1: GPU Media Worker

`homework-01/code/nb-homework-1.ipynb` generates 10 scenes from the play in one run on a Sana Endpoint (Nebius Serverless AI, preemptible L40S), records startup, model load and per-asset time, and projects the cost per asset to N = 1000.

```bash
uv sync
cd homework-01/code
uv run jupyter lab
```

Then follow the notebook: create the Endpoint from the [Sana template](https://console.nebius.com/serverless/endpoint/create?template=sana), run cell 1 right after **Create**, stop the Endpoint before cell 5. The Endpoint URL and token are saved to `homework-01/code/.env`, which Git ignores. Results land in `homework-01/code/runs/`.

## Characters

The painted boy is an original character designed for this project. He is not a reproduction of any existing artwork.

## Credits

> Based on the play  
> *«І у повітрі летить любов»*  
> by Sofiia Bohatova
>
> За п'єсою *«І у повітрі летить любов»*  
> Софії Богатової

- **Original play:** Sofiia Bohatova
- **Adaptation, AI-generated illustrations and animation, narration pipeline, technical implementation:** Oleh Bohatov

## Licences

- **Code**: MIT, see [LICENSE](LICENSE).
- **Helper modules** in `homework-01/code/` (`common.py`, `image.py`, `models.py`, `share_card.py`) come from the DataTalks.Club course repository, MIT, © 2026 Nebius and DataTalks.Club. See [LICENSE-course-helpers](homework-01/code/LICENSE-course-helpers).
- **Fonts**: Inter, SIL Open Font License, see `homework-01/assets/fonts/OFL.txt`.
- **Play text and generated illustrations**: see [CONTENT-LICENSE.md](CONTENT-LICENSE.md).
