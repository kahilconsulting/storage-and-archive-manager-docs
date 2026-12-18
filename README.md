# Storage and Archive Manager documentation

Public documentation for Storage and Archive Manager by Kahil Consulting, published at https://docs.kahilconsulting.com/.

Everything in this repository is public, including its history. Never commit client names, pricing, internal
environment names or IDs, or anything from the product's private repository that is not written for prospects.

## Edit a page

Pages are Markdown files in `docs/`. The menu order is `nav` in `zensical.toml`. Push to `main` and the GitHub Action
`Publish docs` rebuilds and publishes the site in a minute or two.

## Preview on your computer

```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\zensical serve
```

Then open http://127.0.0.1:8000/.

## How it looks like kahilconsulting.com

- `docs/stylesheets/kc.css`: the website's colours, font (Inter), buttons, cards, header and footer.
- `overrides/partials/header.html` and `footer.html`: the website's header (logo, links, "Book a free Storage Check")
  and dark footer, built on the theme's own templates.
- `docs/assets/`: the website's logos and favicon.

Built with [Zensical](https://zensical.org/), the successor to Material for MkDocs, from the same team.

&copy; Kahil Consulting Pty Ltd. All rights reserved. This content is not open source.
