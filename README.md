# TDS Virtual TA

I built this for my Tools in Data Science course. It’s a small Flask API that answers common course questions and links back to the relevant Discourse threads.

The app loads saved answers from [`kb.json`](kb.json). It scores each entry by matching keywords, related terms, and categories against the question, then returns the best match. If nothing matches, it points the student to the course forum. Matching uses only the question text, so no API key is needed.

## Run it locally

From the repository folder:

```sh
python -m pip install -r requirements.txt
python app.py
```

Send a JSON request to `POST /` or `POST /api/`. Here’s a PowerShell example:

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:5000/api/ -ContentType 'application/json' -Body '{"question":"How do I install Python for TDS?"}'
```

The response has an `answer` and a list of `links`, each with a URL and label. You can also check `GET /health` to see whether the app is running and how many entries it loaded.

[`scraper.py`](scraper.py) is a separate script for collecting Discourse posts into JSON. The API reads its saved answers from `kb.json` when it starts.

[MIT License](LICENSE)
