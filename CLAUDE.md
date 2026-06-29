# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This repository is GitHub's "Hello World" tutorial project, published as a GitHub Pages site. It is a static website with no build step, no package manager, no dependencies, and no test suite — there is nothing to compile, lint, or run tests for.

## Structure

- `index.html` — the single page rendered at the site's root.
- `styles.css` — styles for `index.html` (octocat image sizing, paragraph font/layout).
- `images/create-octocat.png` — image referenced from `README.md`.
- `README.md` — the tutorial instructions for using GitHub/GitHub Pages (not project documentation in the usual sense).

## Working on this site

- There is no build process: edits to `index.html` or `styles.css` take effect as soon as they're committed and pushed, since GitHub Pages serves these files directly.
- To preview changes locally, simply open `index.html` in a browser — no local server is required.
- Keep changes scoped to plain HTML/CSS; the project intentionally has no JavaScript, framework, or tooling.
