<div align="center">

<img src="images/logo.svg" width="96" alt="WatchWise logo">

# WatchWise

**Pick a few films you love. Get films like them, and see what they have in common.**

<a href="#install"><b>Get Started</b></a>

<sub>Free, no API key · No model download · Comes with 32 films · <a href="docs/guide.md">Guide</a></sub>

</div>

<p align="center">
  <img src="images/screenshot.png" width="880" alt="WatchWise suggesting Blade Runner 2049, Avatar, The Martian and The Matrix for someone who likes Interstellar and Arrival, with the similarity and shared themes of each">
</p>

## What It Does

Choose up to five favourite films. WatchWise compares their stories and genres with every other film in
the catalogue and shows the closest matches.

- **Explains every pick.** Each film shows how similar it is, and the words it shares with your
  favourites.
- **Filters the results** by genre, year, running time and rating.
- **Keeps a watchlist.** Save films as you go, then download the list.
- **Works with your own films.** Upload a CSV of up to 50,000 titles.
- **Shows posters** if you add a free TMDB key.

## Install

You need Python 3.12. Then run:

```bash
git clone https://github.com/CaptainBlue793/Watchwise.git
cd Watchwise
python -m pip install -r requirements.txt
python -m streamlit run Watchwise.py    # opens WatchWise at http://localhost:8501
```

## Your First Picks

1. Under **Films you love**, choose one or more films, such as *Interstellar* and *Arrival*.
2. Click **Find my next watch**.
3. Click **Save for later** on the ones you like. They appear under **Your watchlist**.

## Use Your Own Films

The built-in catalogue is small, so WatchWise is most useful with your own. Upload a CSV in the sidebar
with a `title` and an `overview` column. You can add genres, years, ratings and running times too.
[The guide](docs/guide.md#bring-your-catalog) lists every column, and the app has an example to
download.

## How It Works

<p align="center">
  <img src="images/diagrams/01-overview.svg" alt="How WatchWise works: the film catalogue is checked and turned into TF-IDF numbers; your favourites are combined and every film is ranked by cosine similarity; your filters are applied; the suggestions appear with their shared terms, and the watchlist can be downloaded as CSV">
</p>

<p align="center"><sub>🟦 your films · 🟩 processing · 🟨 your filters · 🟥 interface · 🟧 files you download</sub></p>

1. **Describe.** Each film's story and genres become a list of weighted words. Rarer words count for
   more.
2. **Compare.** WatchWise averages your favourites, then measures how much each film overlaps with that
   average.
3. **Explain.** It shows the shared words that contributed most.

### Understanding Your Results

- The similarity score measures shared words. It doesn't predict how much you'll like a film.
- Scores are often low, even for good matches, because short descriptions share few words.
- Films with nothing in common with your favourites are left out.
- The results stay the same until you search again.

### Built With

Python, scikit-learn, pandas and Streamlit, with 15 tests. [The guide](docs/guide.md) covers posters,
catalogue rules and how to run the tests.

## Good To Know

- The built-in films have no ratings, so the rating filter only helps with your own catalogue.
- Uploading a new catalogue clears your watchlist.
- Your watchlist lasts until you close the page. Download it to keep it.
- Films are matched by words, so two similar stories told in different words may not match.

This product uses the TMDB API but is not endorsed or certified by TMDB.
