# Satellite Emergency Triage Console

A single-file, vanilla HTML/CSS/JavaScript web app for searching satellite or aerial imagery with a RAG image search API and screening returned images with a llama-server Vision-Language Model (VLM).

The app was designed for the Unibap x UU AI Society workshop workflow:

1. Search an indexed image collection using a text query.
2. Retrieve candidate image URLs from the RAG API.
3. Send each image to a local VLM through the OpenAI-compatible llama-server API.
4. Display structured, human-reviewable triage results.

---

## Features

- Single HTML file: no frameworks, no build step, no CDN dependencies.
- Minimal dark-theme UI.
- Configurable RAG and VLM server URLs.
- Search query input with mode-specific suggestion chips.
- Sequential VLM analysis of retrieved images.
- Live result cards with image, rank, similarity score, verdict, and finding.
- Live statistics counters.
- Visible error banner for RAG search or VLM model-fetch failures.
- Per-image VLM failure fallback to `UNCLEAR`.
- Mission-specific prompts and verdict mappings.

---

## Mission Profiles

The app includes four mission profiles.

### 1. Civil Response

Screens infrastructure for visible damage or operational stress.

Suggested queries include:

- bridge
- flooded road
- collapsed structure
- port congestion
- runway obstruction
- industrial fire

Verdicts:

- `DAMAGED` — flagged
- `UNCLEAR` — needs review
- `INTACT` — clear

### 2. Military / ISR

Screens infrastructure for operational status and strategic indicators.

Suggested queries include:

- airfield
- port facility
- road network
- industrial complex
- logistics hub
- bridge crossing

Verdicts:

- `COMPROMISED` — flagged
- `UNCLEAR` — needs review
- `OPERATIONAL` — clear

### 3. Helicopter LZ

Screens images for potential helicopter landing-zone candidates for human review.

Suggested queries include:

- open field
- flat clearing
- sports field
- large parking lot
- farmland clearing
- open terrain near road

Verdicts:

- `CANDIDATE` — possible candidate for review
- `UNCLEAR` — needs review
- `UNSUITABLE` — not a visible candidate

### 4. Road Runway

Screens images for possible emergency road-runway candidates for human review.

Suggested queries include:

- straight highway
- long straight road
- wide paved road
- road through farmland
- empty road
- straight road segment

Verdicts:

- `CANDIDATE` — possible candidate for review
- `UNCLEAR` — needs review
- `UNSUITABLE` — not a visible candidate

---

## Safety Notice

The Helicopter LZ and Road Runway modes are **screening tools only**.

They do **not** certify that a site is safe, legal, usable, or operationally suitable. Any candidate must be verified by qualified personnel using current local data, weather, terrain, obstacles, permissions, legal constraints, traffic conditions, and field inspection.

The VLM can be wrong. Treat results as decision support for human review, not as final operational authority.

---

## Expected APIs

The app calls two services.

### RAG Image Search API

Default base URL:

```text
http://SERVER_IP:8000
```

Search endpoint:

```http
POST /search
Content-Type: application/json
```

Request body:

```json
{
  "query": "airport runway",
  "k": 20
}
```

Expected response shape:

```json
{
  "results": [
    {
      "rank": 1,
      "filename": "Color_5058_59706_tile_00_00",
      "score": 0.3338,
      "image_url": "/images/Color_5058_59706_tile_00_00"
    }
  ]
}
```

The app renders images from:

```text
{ragServer}{image_url}
```

For example:

```text
http://SERVER_IP:8000/images/Color_5058_59706_tile_00_00
```

### llama-server VLM API

Default base URL:

```text
http://SERVER_IP:8080
```

Model discovery endpoint:

```http
GET /v1/models
```

The app uses the first available model ID returned by this endpoint.

VLM analysis endpoint:

```http
POST /v1/chat/completions
Content-Type: application/json
```

The app sends one image at a time using an OpenAI-compatible chat completions request with:

```json
{
  "temperature": 0.1,
  "max_tokens": 80,
  "chat_template_kwargs": {
    "enable_thinking": false
  }
}
```

---

## How to Run

Because this is a single static HTML file, you can open it directly in a browser:

```text
satellite_emergency_triage_console.html
```

However, depending on your browser and server CORS settings, it is often better to serve it locally:

```bash
python3 -m http.server 3000
```

Then open:

```text
http://localhost:3000/satellite_emergency_triage_console.html
```

Replace `SERVER_IP` in the UI with the IP address provided by the workshop organizers.

---

## Usage

1. Open the HTML file in a browser.
2. Enter the RAG server URL, for example:

   ```text
   http://SERVER_IP:8000
   ```

3. Enter the VLM server URL, for example:

   ```text
   http://SERVER_IP:8080
   ```

4. Choose a mission profile.
5. Select `k`, the number of images to retrieve.
6. Enter a query or click a suggested chip.
7. Click **Run**.
8. Review the image cards as VLM analysis completes.

---

## Result Card States

Each returned image is shown as a card.

Each card includes:

- Satellite/aerial image
- Rank
- Similarity score
- Filename
- Analysis status
- Verdict badge
- Short finding

Card colors:

- Red: flagged or candidate result
- Amber: unclear result
- Green: clear, operational, intact, or unsuitable result depending on mode

---

## Stats Bar

The stats bar updates live while analysis runs.

For Civil Response and Military / ISR modes:

- Total images
- Flagged
- Unclear
- Clear

For Helicopter LZ and Road Runway modes:

- Total images
- Candidates
- Unclear
- Unsuitable

---

## Error Handling

The app shows a visible error banner if:

- RAG `/search` fails
- VLM `/v1/models` fails
- the RAG response does not contain a `results` array
- no VLM model ID is found

If an individual image-level VLM request fails, that card is silently marked:

```text
VERDICT: UNCLEAR
FINDING: Analysis failed; image requires manual review.
```

---

## Development Notes

- All code is contained in one `.html` file.
- There are no external dependencies.
- CSS and JavaScript are embedded directly in the HTML.
- VLM analysis is intentionally sequential to reduce server load.
- The app uses constrained VLM prompts to make responses easier to parse.
- The response parser expects this structure:

```text
VERDICT: [VALUE]
FINDING: [short sentence]
```

Supported verdict values:

```text
DAMAGED
COMPROMISED
UNCLEAR
INTACT
OPERATIONAL
CANDIDATE
UNSUITABLE
```

---

## Recommended Workshop Settings

While developing or testing on a shared server:

- Start with `k=5` or `k=20`.
- Use short, specific search queries.
- Prefer precise classification prompts.
- Keep `temperature` low for repeatable output.
- Keep `max_tokens` low for faster parsing and reduced load.
- Manually inspect important results.

---

## Files

```text
satellite_emergency_triage_console.html  # Main single-file web app
README.md                               # Project documentation
```

---

## Possible Future Improvements

- Add a separate “Max VLM images” cap independent of RAG `k`.
- Add copy-image-URL buttons on each card.
- Add export to CSV/JSON.
- Add manual “mark for review” workflow.
- Add side-by-side comparison mode.
- Add timeout controls with `AbortController`.
- Add optional VLM streaming support.
- Add prompt editor for advanced users.

---

## License

No license specified. Add one before distributing or publishing the project.
