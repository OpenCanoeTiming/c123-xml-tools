# C123 XML Tools

Standalone browser tools for race organisers and timekeepers who work with Canoe123 XML files during and after a canoe slalom race. Each tool is a single HTML file that runs in the browser; the race data you open stays on your computer.

**Live tools:** https://opencanoetiming.github.io/c123-xml-tools/

> **Status: in use.** These tools are not part of the Rebuild 2026/27 of the on-site applications and have no separate legacy line: `main` is what the live site serves.

## How it fits with the other projects

[OpenCanoeTiming](https://github.com/OpenCanoeTiming) is a set of open-source tools that work alongside Canoe123, the timing software used at canoe slalom races in Czechia.

```text
Canoe123 (timing software on the timing PC)
   │  live TCP feed + XML results file
   ▼
c123-server              venue laptop: the single source of truth for the clients
   ├──► c123-scoreboard      big screens and LED walls at the venue
   ├──► c123-penalty-check   tablets for checking and correcting gate penalties
   └──► c123-live-mini       public live results on the internet

timing-design-system     shared styles for the server's admin page, penalty-check and the XML tools
c123-xml-tools           standalone browser tools for Canoe123 XML files
```

## Tools

### [Penalties Quality Analyzer](penalties-quality-analyzer/)

Finds penalties that were entered or changed after a run was over, and counts them per gate and race. Frequent corrections at one gate point to a judge position or gate placement worth looking at. The table copies to the clipboard for a spreadsheet.

### [Race Combinator](race-combinator/)

Combines the results of two races into one ranking, for example day 1 and day 2, or course A and course B: you pair the classes, it ranks by the sum of placements, then by the sum of times, overall and by age category. The tables copy to the clipboard for a spreadsheet.

### [Participant Adder CZ](participant-adder-cz/)

Adds a late-registered competitor straight into the Canoe123 XML file: it searches a Czech canoe registry CSV, fills in the competitor's data, and writes both the participant and the start-list entries back to the file. Canoe123 must be stopped while the file is edited. Needs Chrome or Edge (File System Access API).

## Usage

1. Open a tool from the [live site](https://opencanoetiming.github.io/c123-xml-tools/), or download its HTML file.
2. Drop in the XML file(s) from Canoe123.
3. Read the result, copy it out, or (Participant Adder) save the file.

There is no server and no build step. The pages load the shared stylesheet of [timing-design-system](https://github.com/OpenCanoeTiming/timing-design-system) from GitHub Pages. Each tool's folder has a `readme.md` with the details.

## Where this is going

The tools stay single HTML files that work without installation; new ones are added when race organisers need them.

## License

[MIT](LICENSE)
