# Cybersecurity Tools Cheat Sheet — README

This repository contains an **interactive Cybersecurity Tools Cheat Sheet** (HTML) that lists essential offensive and defensive tools, grouped by technique. It’s built as a compact, easy-to-use reference for learners and practitioners who want quick info about tools used in information gathering, scanning, exploitation, post-exploitation, and more.

> NOTE: This project is a work-in-progress. I am actively developing richer tool metadata (install commands, short usage examples, MITRE ATT&CK mappings, defender notes, and references). See the **Development / PR** section below.

---

## What this cheat sheet contains (current)

* `Tools Cheatsheet.html` — the interactive HTML file (Tailwind CSS) with categorized tool tiles and short tool descriptions.
* Visual layout: grid of categories (Information Gathering, Vulnerability Scanning, Password Attacks, Exploitation, Post-Exploitation, Privilege Escalation, Persistence, Network Analysis, Malware Analysis, and more).
* Each tool tile has a short description and an **Explain Tool** (button) action that shows a concise explanation.
* Static tool data is currently embedded in the HTML.

---

## What i am building (in development)

I am expanding the cheat sheet to include richer, structured metadata for each tool so the sheet becomes a small knowledge base, not just a list. Planned additions:

* **Install command** (one-liner) — so users can quickly install the tool in a lab: `apt`, `pip`, or official download link.
* **Quick usage examples** — 1–3 practical commands showing how the tool is commonly used.
* **Common use cases** — short notes on when to use the tool (eg. port scanning vs OS detection for Nmap).
* **MITRE ATT&CK mapping** — link each tool to relevant ATT&CK technique IDs to help map offensive activity to known techniques.
* **Defender notes / Detection** — short guidance on what logs or alerts defenders might see when the tool is used, plus quick mitigations.
* **References / docs** — 1–2 links to official docs, wikis, or high-quality tutorials.
* **Tags & filtering** — allow filtering by category, platform, or MITRE tag.
* **Data-driven approach** — move tool metadata into a `tools.json` so updates are easier (no HTML edits required).

These features are under active development and will land as small PRs. Contributions are welcome.

---

## How to use the current HTML file

1. Open `Tools Cheatsheet.html` in your browser (Chrome / Firefox recommended).
2. Search for category you want.
3. Get your cursor on tool buton to see a short description.
4. Click **Explain Tool** (buttton) to open the detailed popup with more info (where available).

---

## Development / PR process

I am keeping development lightweight and modular. Short notes on workflow:

* **Feature branches:** Each new feature (eg. `feature/tools-json`, `feature/mitre-mapping`) is developed in a separate branch.
* **Small PRs:** We prefer small, focused PRs (one change, one feature). That makes reviews and rollbacks easier.
* **Data-first:** New tool details should be added to `tools.json` (or the HTML `script` block) rather than changing HTML markup.
* **Code style:** Use existing Tailwind classes and keep UI changes minimal and consistent.
* **Testing:** Open `Tools Cheatsheet.html` in a browser after edits — verify tool modal, copy buttons, and link targets.
* **Documentation:** Any new field (eg. `mitre`, `defense`) must be documented in the `README` and added to the modal template.

If you want to contribute, create a branch, make the change, and open a PR with a short description and one example entry added to `tools.json`.

---

## Data model (recommended)

I plan to use a simple JSON structure for each tool. Example entry:

```json
"nmap": {
  "name": "Nmap",
  "category": "Information Gathering",
  "short": "Network discovery and port scanner.",
  "install": "sudo apt update && sudo apt install -y nmap",
  "examples": [
    "nmap -sS -T4 -p- 10.10.10.10",
    "nmap -A -T4 10.10.10.10"
  ],
  "mitre": ["T1046"],
  "defense": "Look for large numbers of TCP SYN packets from a single source; monitor IDS and firewall logs.",
  "refs": ["https://nmap.org/"]
}
```

---

## Responsible use & legal notice

This cheat sheet is for **educational and defensive** use only. Do **not** use these tools on networks or systems you do not own or have explicit permission to test. Unauthorized testing can be illegal and unethical.

---

## How you can help

* File an issue or open a PR with corrections, missing tools, or improved examples.
* Add short detection notes if you have defender context (SIEM, IDS signatures).
* Add MITRE ATT&CK mappings where appropriate.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for full details.

---

## Contact / Author

Cyber Buddy, github.com/yours-cyber-buddy .
