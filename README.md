# anti-trending

GitHub Trending, without the AI agent projects.

Half of GitHub Trending is AI agent projects now, so it is hard to find the odd and interesting repos. This hides them. A small hobby script.

## Usage

```bash
pip install -r requirements.txt
python anti_trending.py
python anti_trending.py --since weekly --save
python anti_trending.py --language rust
```

`--save` writes the results to `results/YYYY-MM-DD-<period>.md`.
