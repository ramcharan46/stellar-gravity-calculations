# Stellar Gravity Calculations — PRO-C131

Reads star mass and radius columns, converts values from solar units to SI units, and derives gravity from the converted data.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Keep `stars.csv` beside the script. The code discards the first entry from its mass and radius lists.

```sh
python -m pip install pandas
python gravity.py
```

## Repository contents

- [gravity.py](gravity.py)
- [stars.csv](stars.csv)

The gravity formula also multiplies the already-converted values by Earth unit factors. Treat the printed results as exercise output until the calculation is corrected to use `G × mass / radius²` with SI units.
