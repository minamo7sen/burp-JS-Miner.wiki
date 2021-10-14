Welcome to the burp-JS-Miner wiki! (This is still a WIP.)

## Background
- A zero-configuration scanner extension that tries to find interesting stuff in static files.
- Based on the raised issues, manual analysis should always follow.

## Features / Scanners
| Scanner Name | Target Files | Scan Type | Note     |
|:------------:|:------------:|:---------:|:--------:|
Secrets | JS, JSON | Passive | Uses a generic complex regex (which can yield false positives). Adding regexes for known keys format might be included in a future release.
Dependency Confusion (1) | JS, JSON | Passive but connects to NPM website to verify potential issues | Runs a regex to identify potentially disclosed NPM packages
Dependency Confusion (2) | JS,JSON, CSS | Passive but connects to NPM website to verify potential issues | Tries to find disclosures such as "/node_modules/<pkg_name>"
SubDomains | JS, JSON | Passive
Cloud URLs | JS, JSON | Passive
Inline B64 JS Source Mapper | JS | Passive
Active JS Source Mapper | JS | Active
Static Files Dumper | JS, JSON, CSS, MAP | Passive

## What's included in Burp's passive scanner?
- Secrets
- Dependency Confusion
- SubDomains
- Cloud URLs
- Inline B64 JS Source Mapper
Starting from JS Miner v1.13, it is possible to disable these scans. They can still be launched on-demand (from the context menu).
