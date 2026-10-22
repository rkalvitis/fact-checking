# Image scraping workflow

1. Create a virtual environment if desired and install dependencies:
   ```
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Run the scraper from the project root. The defaults target
   `knowledge_store/converted_datastore/text_related/image_related_store_text_val/0.json`
   and will save images to `scrapped_images` plus an enriched JSONL file located next to the input file:
   ```
   python scrape_images.py
   ```

3. Optional flags:
   - `--image-dir` – custom output directory for downloaded images.
   - `--output` – path for the enriched datastore (defaults to `<input>_scraped.jsonl`).
   - `--max-images` – cap number of images saved per page (default 5).
   - `--max-image-bytes` – set max bytes per image download (default 5MB).
   - `--timeout` – HTTP timeout in seconds (default 15).

4. The resulting JSONL extends each record with:
   - `published_date`: ISO timestamp when detectable.
   - `image_paths`: paths to downloaded files inside `scrapped_images`.
     Each download is organized as `scrapped_images/{jsonID}/{urlId}/{imageIndex}.ext`,
     where `jsonID` is derived from the source JSON filename, `urlId` is the
     zero-based position of that URL within the file, and `imageIndex` reflects
     the order images were scraped from the page.
   - `error`: contextual warning when an article or image download fails.

5. All downloaded assets are ignored by git via `.gitignore`.
