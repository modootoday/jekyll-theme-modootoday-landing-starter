---
title: Features
description: Explore the publishing, strict security, discovery, offline, and accessibility features built into Example Product.
summary: Example Product combines plain Markdown authoring with strict CSP, validated schema output, progressive hero visuals, command-palette search, offline caching, and print-ready layouts.
sources:
  - https://github.com/modootoday/jekyll-theme-modootoday
  - https://www.rfc-editor.org/rfc/rfc9116
---
# Features built for dependable product sites

Example Product keeps authoring minimal while shipping the security, discovery, and reading capabilities modern product websites need.

## Publishing without build lock-in

Pages live as plain GitHub-Flavored Markdown files with clean front matter. No client-side framework bundle or fragile plugin chain is required, so repositories build reliably on classic GitHub Pages and inside standard Jekyll environments.

- **Structured layouts**: dedicated templates for product homepages, [pricing tables](/pricing/), [download releases](/download/), [legal notices](/privacy/), and minimal confirmation flows.
- **Navigation as data**: manage header and footer links from `_data/nav/main.yml` and `_data/nav/footer.yml`.
- **Markdown twins**: every published page pairs cleanly with its source Markdown representation for archival and automated reading.

## Strict security and schema compliance

Security and metadata checks run directly against the source tree and the built output before deployment.

- **Strict CSP**: theme and site scripts load as external modules with no inline script execution.
- **Strict schema validation**: JSON-LD structured data is validated against site configuration and page front matter.
- **RFC 9116 disclosure**: `.well-known/security.txt` declares a contact channel, expiration timestamp, and supported languages.
- **Clean transport**: zero mixed HTTP assets and zero unsafe DOM injection sinks across custom scripts.

## Progressive visual enhancement

The landing hero pairs a responsive WebP poster image with a lightweight ES module (`orbit.js`) rendered inside an isolated SVG stage. When JavaScript is disabled or `prefers-reduced-motion: reduce` is active, the static poster stays in place with zero layout shift.

## Discovery, search, and offline access

Readers and automated agents can both locate accurate information quickly:

- **Command-palette search**: built-in JSON index paired with keyboard-first palette navigation.
- **Web app manifest and offline support**: installable as a progressive web app with a compact short name.
- **Print and reading helpers**: clean print styles, estimated reading time, link previews, and quick AI page actions.
- **Machine discovery files**: `llms.txt`, `llms-full.txt`, `robots.txt` with `Content-Signal`, `sitemap.xml`, `feed.xml`, and `.well-known/tdmrep.json`.

Ready to try it? Review [Pricing](/pricing/) or grab the current package on [Download](/download/).
