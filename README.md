# AI Design Tool Finder

**[Open the tool finder](https://ai-design-tools-comparator.vercel.app/)** · [Project walkthrough](https://tzirlportfolio.vercel.app/projects/ai-comparator) · [Portfolio](https://tzirlportfolio.vercel.app/)

I built this directory to help designers choose a tool for the task in front of them. The catalogue covers 47 AI tools and supporting resources across 12 stages of design.

[![Tool finder showing task shortcuts, pricing filters and comparison cards](https://tzirlportfolio.vercel.app/projects/ai-comparator/main.jpg)](https://ai-design-tools-comparator.vercel.app/)

## Try it

1. Choose **Build a site** or search for a task such as prototyping.
2. Filter by pricing model and select two or three tools.
3. Change filters without losing your selections, then open **Compare** to review the tools side by side.
4. Use **Export CSV** to download all results matching the current filters.

Pricing categories are a guide. Check the provider’s website for current plans.

## How it works

[The HTML page](index.html) contains the catalogue as JSON and the JavaScript for filtering, comparisons and export. [The stylesheet](finder.css) adapts the card grid and comparison dialog for smaller screens. All filtering and file generation happen in the browser.

## Run locally

From the repository root, start a static server with Python 3.

```sh
python3 -m http.server 8000
```

Open [localhost on port 8000](http://localhost:8000/). No build step, API key or account is required.
