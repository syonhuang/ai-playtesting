# Playtesting AI Agent Comparison

This project investigates whether an LLM-based gameplay agent can serve as a proxy for human A/B playtesters. Four browser-based mini-games were evaluated using original (A) and modified (B) versions. Engagement, functionality, and willingness to continue playing were each rated from 1 to 10, yielding a total score out of 30.

## Games and modifications

| Game | Original | Modified | Design change |
|---|---|---|---|
| Water Sort | [A](water_sort_A/) | [B](water_sort_B/) | Distinct outline around the selected tube |
| Gem Match | [A](gem_match_A/) | [B](gem_match_B/) | Move allowance increased from 20 to 30 |
| 2048 | [A](2048_A/) | [B](2048_B/) | Clearer instructions and a tile-merging example |
| Retroban | [A](retroban_A/) | [B](retroban_B/) | Improved contrast between player, boxes, walls, floor, and targets |

The game modification prompts instructed ChatGPT to preserve unrelated mechanics and interface elements and introduce no additional dependencies. A separate API-based agent performed the evaluation without access to the modification conversation.

Upstream sources: [Water Sort](https://github.com/mashukui/web-games), [Gem Match](https://github.com/gamelabz/html5-game-match-3), [2048](https://github.com/Hanazar-Games/2048-Original/tree/d5623620faa81a7f11dc92fa1dca235a64e96063), and [Retroban](https://github.com/607011/Retroban). Use the archived versions in this repository for replication rather than current upstream versions.

## Repository structure

```text
ai-playtesting/
├── water_sort_A/ and water_sort_B/
├── gem_match_A/ and gem_match_B/
├── 2048_A/ and 2048_B/
├── retroban_A/ and retroban_B/
├── agent/
│   ├── playtester_v3.py
│   └── requirements.txt
├── data/
│   ├── ai_results.csv
│   ├── human_results.csv
│   └── playing_order.csv
├── AI_CODE_PROMPTS.txt
├── REPRODUCTION.txt
├── Playtesting_AI_Agent_Comparison.pdf
└── README.md
```

## Setup

The experiment uses Python, the OpenAI API (`gpt-5.4-mini`), Playwright Chromium, Pillow, and python-dotenv. An API key and API billing access are required for AI replication, but not for playing the games or inspecting the recorded data.

Windows PowerShell:

```powershell
git clone https://github.com/syonhuang/ai-playtesting.git
cd ai-playtesting\agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m playwright install chromium
```

If the dependency file is unavailable, install with `python -m pip install openai playwright pandas python-dotenv pillow` instead. Create an `.env` file inside `agent/` containing:

```dotenv
OPENAI_API_KEY=YOUR_KEY
OPENAI_MODEL=gpt-5.4-mini
```

Never commit the API key, `.env`, or virtual environment.

The original agent uses [GitHub Pages](https://syonhuang.github.io/ai-playtesting/). To host locally, run `python -m http.server 8000` from the repository root in a separate terminal and set `BASE_URL` in `agent/playtester_v3.py` to `http://localhost:8000`. Water Sort uses `/water-sort/index.html` inside each variant directory. The other games use `/index.html`.

## AI experiment

From the activated environment in `agent/`, optionally run a pilot:

```powershell
python playtester_v3.py --game gem_match --version A --seconds 120 --max-actions 30 --pilot
```

Run the formal experiment:

```powershell
python playtester_v3.py --seconds 120 --max-actions 30 --repeats 5 --budget 6.0
```

This schedules 40 trials (four games × two versions × five trials), shuffled using seed 42. Each trial starts with a fresh browser context and gameplay history. The agent receives screenshots at 1280 × 800 resolution, selects one click, drag, keypress, or wait action at a time, and observes the resulting screen. Trials stop at the time or action limit. The time limit includes inference and may be exceeded by an in-flight request. The budget is an estimate, not a hard spending cap. The historical run cost approximately $4.44. Model outputs and gameplay are not fully deterministic.

Outputs are written to `agent/results_v3/`, including `experiment_results.csv` and trial-specific screenshots, action logs, and result JSON files. Archive existing outputs before rerunning because results are appended. Pilot results are separate from formal results.

### Evaluation prompts

The exact executable prompts are `ACTION_PROMPT` and `RATING_PROMPT` in [playtester_v3.py](agent/playtester_v3.py). Their main instructions are:

- Actively play using screenshots and visible controls, without inspecting source code or inferring hidden state.
- Choose one meaningful action per turn and use observed feedback to adjust subsequent actions.
- Rate engagement, functionality, and willingness to continue on a 1–10 scale, with a justification for each rating and a summary of gameplay and difficulties.
- Evaluate each version independently, without inventing experiences or comparing against other versions. Unsuccessful interaction is recorded as missing data (zero), not a valid rating.

Game modification and agent development prompts are documented in [AI_CODE_PROMPTS.txt](AI_CODE_PROMPTS.txt), with reconstructed entries explicitly identified.

## Human experiment

For replication, recruit six other participants who have not previously played either version. Assign anonymous IDs P01–P06. For each game independently, randomly select three participants to play A first and the remaining three to play B first. Each participant plays all eight versions and provides the same three 1–10 ratings after each version. Record the actual playing order and all individual ratings. Keep full participant names outside the public repository.

The historical dataset contains 48 human evaluations (144 ratings). The reported order is balanced, with three A-first and three B-first participants per game. Random assignment was not independently verified, and prior exposure and reuse of ratings in the reported rerun are limitations of the historical experiment.

## Recorded results

| File | Contents |
|---|---|
| [ai_results.csv](data/ai_results.csv) | 40 recorded AI evaluations, including game, version, original trial ID, trial number 1–5, readable trial label, three ratings, justifications, and quality flags |
| [human_results.csv](data/human_results.csv) | 48 individual human evaluations, including anonymous participant ID, unique trial ID, game, version, playing position, and three ratings |
| [playing_order.csv](data/playing_order.csv) | Playing order for all six participants across all four games (AB = original first, BA = modified first) |

Rating columns are `engagement`, `functionality`, and `willingness_to_continue`. Human `play_position` is 1 for the first version and 2 for the second version of a game. AI `trial_number` identifies Trial 1 through Trial 5 within each game-version combination, numbered in original CSV row order.

One Water Sort B trial (`308ec6d180`) navigated to Breakout and is flagged `wrong_game_navigation`. It is retained in the historical primary analysis and excluded in a sensitivity analysis. Consequently, only four uncontaminated Water Sort B trials are available. A strict replication should collect an additional valid independent trial for this condition.

## Reproducing the analysis

1. Use the formal AI and individual human CSV files above, excluding pilot results.
2. Group each dataset by game and version and calculate the mean of each rating category.
3. Sum the three mean ratings to obtain the mean total score out of 30.
4. Subtract the original (A) mean from the modified (B) mean for each game and metric.
5. Compare the signs of the human and AI differences, treating zero as neutral. Human comparisons are paired by participant, whereas AI evaluations are separate sessions.
6. Repeat the Water Sort B comparison without the flagged trial as a sensitivity check.

The historical total-score preferences agreed in one of four games. The small sample, participant eligibility and randomization concerns, and the compromised AI trial limit generalization.

See the [final report](Playtesting_AI_Agent_Comparison.pdf) for the full results, tables, figure, and discussion, and [REPRODUCTION.txt](REPRODUCTION.txt) for supplementary reproduction notes.
