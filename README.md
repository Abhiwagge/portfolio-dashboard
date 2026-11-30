# Portfolio Dashboard

One page that shows the outcome of my data projects instead of the code that
produced it. Every chart on the page is a real figure from one of my own
analysis runs.

**Live page:** https://woxkrfw23y80k.space.mcode.io

## Business Problem

A recruiter who opens a GitHub profile sees repositories and code. The
result - the chart that shows what the data actually said - is buried inside
notebooks and image files. This page puts the finding first, next to the
chart that proves it and a link to the code behind it.

## Dataset

The page is built from two sources, both of them my own work:

- the chart images stored inside my executed Jupyter notebooks (the real
  matplotlib and seaborn figures from the analysis runs);
- the PNG and JPG figures already committed to the analysis repositories
  (the Amazon Sales dashboard charts and the Power BI screenshot).

There is no sample or mock data anywhere on the page: every image is a
figure that one of my analyses produced.

## Method

`index.html` is hand-written HTML, CSS and JavaScript - no framework and no
CDN, so the page loads fast and stays readable as plain source. A build
script walks the repositories, pulls the chart images out of the notebooks,
copies them into `assets/` and writes the page with the real file names.

## Key Insights

The page carries the findings of five projects: quick-commerce demand for
Blinkit, Diwali buyer segmentation, Flipkart price and discount behaviour,
Pizza Hut category revenue, and hotel booking operations.

## How to Run

Open `index.html` in any browser, or serve the folder:

```bash
python -m http.server 8000
```

## Requirements

- Python 3.9+ (only to rebuild the page from the notebooks)
- A browser - the page itself is static HTML, CSS and JavaScript

## Screenshots

The page is the screenshot: it holds every chart from every project.

## License

MIT - see `LICENSE`.
