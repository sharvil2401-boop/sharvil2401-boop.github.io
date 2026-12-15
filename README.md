# Sharvil Upadhye — personal portfolio

Source for my portfolio site, live at **<https://sharvil2401-boop.github.io/>**.

A single self-contained page: satellite altimetry, river hydraulics and Earth observation
work, built around an MSc thesis on estimating Rhine discharge from the SWOT mission.

## What's here

```
index.html                        the entire site (inline CSS + JS, no build step)
assets/profile.jpg                portrait
assets/og-image.png               1200x630 social preview card
assets/Sharvil_Upadhye_CV.pdf     downloadable CV
demos/spotlight-tabs/             the portfolio inside the Spotlight Tabs design (static; source kept locally in spotlight-portfolio/)
```

There is no framework, no bundler and no `npm install`. The page is one HTML file with its
CSS and JavaScript inlined, so it loads fast and will still work unchanged in ten years.
The only external request is to Google Fonts.

## Running it locally

Open `index.html` in a browser, or serve the folder if you want the paths to behave
exactly as they do in production:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Design

Vintage cartographer style: parchment, sepia ink and compass motifs, with an animated
topographic-contour canvas as the background. Typefaces are IM Fell English, Cinzel,
Crimson Text and Special Elite. The layout adapts down to 375 px.

The template was adapted, with permission, from a site by my ITC classmate
Saurabh Bhagchandani.

## Contact form

Submissions go to [Web3Forms](https://web3forms.com) over AJAX, so the form works on
GitHub Pages without any backend. The access key in `index.html` is public by design;
that is how the service is meant to be used. Spam is filtered with a hidden `botcheck`
honeypot field.

## Related

- **Rhine River Monitoring** — the interactive 3D digital twin featured on the site:
  [repo](https://github.com/Sharvil2410/Rhine-River-Monitoring) ·
  [live](https://sharvil2410.github.io/Rhine-River-Monitoring/)
- **MSc thesis** — *River Discharge Estimation from SWOT Altimetry: Intercomparison with
  In-Situ Gauges and Global Models along the Lower Rhine, Germany*, University of Twente
  (ITC), 2026: <https://purl.utwente.nl/essays/108292>

## License

Code is MIT licensed. Personal content, the CV, the portrait and the written copy are not
covered; please do not reuse those.
