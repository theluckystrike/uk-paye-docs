# uk-paye-docs

MkDocs Material documentation site for the [`uk-paye`](https://github.com/theluckystrike/ukmoneycalc)
Rust crate — 2025/26 UK PAYE take-home pay (income tax, the £100k personal-allowance
taper, and Class 1 employee National Insurance).

Live: https://theluckystrike.github.io/uk-paye-docs/

The crate is the math behind the <a href="https://ukmoneycalc.com/">UKMoneyCalc</a>
calculator suite.

## Build locally

```bash
pip install -r requirements.txt
mkdocs serve
```

## Deploy

Pushing to `main` triggers `.github/workflows/docs.yml`, which builds the site
with `mkdocs build --strict` and publishes to the `gh-pages` branch via
`peaceiris/actions-gh-pages`. GitHub Pages serves the `gh-pages` branch.
