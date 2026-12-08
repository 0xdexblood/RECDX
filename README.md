# RECDX v1

A lightweight, single-file query builder for the Wayback Machine CDX API. Pick a recipe, tune the filters, copy the query. Built for passive recon.

![RECDX screenshot](screen.png)


## Features

- 11 ready-made recipes: sensitive files, vanished files, JavaScript, parameters, API surface, admin and auth, dev leftovers, server errors, subdomains, change history and a clean full dump
- Filters for status codes, file extensions, path keywords, mimetypes and custom regex
- Scope control: domain with subdomains, exact host, path prefix or exact URL
- Date range, collapse modes and selectable output fields
- One-click copy for the URL, a `curl` command, or a paging script that walks large results with `resumeKey`
- Dark and light theme, settings saved locally
- No dependencies, no server, no tracking

## Usage

Download `recdx.html` and open it in your browser. That is all you need.

## Disclaimer

Use RECDX only on targets you are authorised to test. The queries go to the public Wayback Machine, not to the target.

![RECDX demo](1.gif)

## Author

Made by [0xdexblood](https://github.com/0xdexblood)
