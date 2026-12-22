# GhostTrace
 
A Chrome extension (Manifest V3) that scans the current page for clickable elements a user could easily miss, such as transparent overlays.
 
## What it checks
 
It looks at links, buttons, form controls and elements with `role="button"`, `onclick` or `tabindex`, and flags:
 
| Signal | Score |
| --- | --- |
| Opacity below 0.1 | 40 |
| Narrower or shorter than 8 px | 20 |
| Large and nearly invisible | 30 |
| A flagged element overlapping another visible target | 40 |
 
Scores are capped at 100. 70 and above is High, 40 to 69 is Medium, and lower is Low.
 
## Using it
 
1. Clone this repository.
2. Open `chrome://extensions` and turn on Developer mode.
3. Choose **Load unpacked** and select the repository folder.
4. Open a page, click the GhostTrace icon and run a scan.
 
`test.html` is a sample page to try it on. To scan it as a local file, enable **Allow access to file URLs** in the extension's details.
 
Findings can be highlighted and located on the page. A short scan history (hostname and counts) is kept in the extension's local storage.
 
## Limitations
 
- These are heuristics. A flag is a reason to look, not proof of a malicious element.
- Legitimate techniques, such as visually hidden native inputs, can be flagged.
- Opacity is read from the element itself, so an element inside a transparent parent can be missed.
 
