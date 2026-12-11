<div align="center">
  <img src="mariana-at-austin-gp.jpg" alt="Mariana Antaya at the Austin Grand Prix, building an F1 prediction model" width="650">
</div>

# 2027 F1 Predictions

An open starter project for building and comparing Formula 1 race predictions throughout the 2027 season.

The goal is to make each forecast reproducible: save the inputs, state the assumptions, keep predictions separate from race results, and compare the forecast with the official classification after the race.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python -m f1_predictions --year 2027 --round 1
```

The starter command loads qualifying data with FastF1 and writes a simple qualifying-order baseline to `outputs/2027/round-01/`. It is a working baseline to build on, not a finished race model. Add practice pace, weather, standings, track history, penalties, or your own features as the season gets closer and the relevant data is available.

## Project layout

```text
2027-f1-predictions/
├── data/                 # Optional, versioned input snapshots
├── docs/                 # Feature notes and model cards
├── outputs/              # Generated forecasts and evaluation
├── src/f1_predictions/   # Data loading and prediction code
├── .gitignore
├── pyproject.toml
└── requirements.txt
```

Generated output files are ignored by Git by default. Commit small, documented input snapshots only when you have permission to share them and include their source and retrieval time.

## Forecast workflow

1. Load the target weekend's practice and qualifying sessions.
2. Record where each input came from and when it was retrieved.
3. Clean and join inputs by driver and session.
4. Generate the forecast without reading the target race result.
5. Save the full predicted order and the assumptions used, including provisional grid assumptions.
6. After the race, compare predictions with the official classification in a separate evaluation step.

Keep forecasts, historical results, and retrospective experiments clearly labeled. Position predictions are rankings, not calibrated probabilities of winning.

## Data and limitations

This repository uses the FastF1 Python package. Session availability and event schedules can change; check the official Formula 1 schedule and verify that the requested session has been published before running a forecast. The initial baseline uses qualifying order only and does not model penalties, weather, race strategy, safety cars, or reliability.

FastF1 is an independent community project and is not affiliated with Formula 1. Respect the terms and attribution requirements of every data source you add.

## Contributing

Issues and pull requests are welcome. When sharing a model or feature, include its data source, assumptions, and a time-ordered validation result so others can reproduce and assess it.

## License

No license has been selected yet. Until a license is added, standard copyright applies and reuse is not granted by this repository.
