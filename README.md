# Static Sites

A collection of static sites hosted with GitHub Pages. Each site lives in its own directory under `sites/` and is opened through its `index.html`.

## 🔗 Live Site

**[https://ajaygupta74.github.io/StaticApp/](https://ajaygupta74.github.io/StaticApp/)**

The home page lists every site under `sites/` that contains an `index.html`.

## About

Each site is stored in its own directory. The home page reads the repository tree and links directly to each site's `index.html`.

- **No build step:** the sites are served directly by GitHub Pages.
- **Easy to browse:** add a directory with an `index.html` under `sites/` to include it on the home page.

## Structure

```
.
├── index.html          # Site list (home page)
└── sites/
    ├── BirthdayCard/
    │   └── index.html
    ├── NewYear/
    │   └── index.html
    └── ...
```
