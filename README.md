# tis-rip

Downloads Toyota repair manuals, collision repair manuals, and electrical wiring diagrams from [Toyota TIS (techinfo.toyota.com)](https://techinfo.toyota.com) and saves them as PDFs, with a generated `index.html` that links every page by section.

Runs on macOS and Windows. Linux should also work once the Chrome path is changed (see [Known limitations](#known-limitations)).

## Status of recent changes

| Change | Status |
|---|---|
| Windows compatibility fixes (UTF-8 handling, non-breaking spaces in section names, absolute paths for Chrome) | Tested successfully on Windows |
| Support for the newer wiring diagram (EWD) format | **Experimental, untested** |
| Single `pdf/` output folder with PDFs named by TIS page ID | **Experimental, untested** |

The experimental changes were added in these four commits:

| Commit | Description |
|---|---|
| `270a4a1` | Added EWD downloader for format used with newer car models |
| `14fbec9` | Dismiss JS alert for direct navigation to SVGZ |
| `a7e48d4` | Use browser cookies to fetch SVGZ |
| `0118ebe` | Flatten pdf output paths |

They only change `rip.py`. If they break anything, go back to the last tested version, commit `c479aeb`, which has all of the Windows fixes. Use one of these methods:

- **Keep the rest of the repository and swap out only `rip.py`:**
  ```
  git checkout c479aeb -- rip.py
  ```
  To return to the latest version later, run `git checkout HEAD -- rip.py`.
- **Undo the four commits permanently** with new commits that reverse them, keeping the history:
  ```
  git revert 0118ebe a7e48d4 14fbec9 270a4a1
  ```
- **Without git:** download the tested [`rip.py`](https://github.com/nlafevers/tis-rip/blob/c479aeb02250d9e1f86b645ed69c73c3c9273409/rip.py) (use the **Download raw file** button) and replace your copy.

After rolling back, PDFs are saved in nested `<Section>/<Subsection>/<Page Title>.pdf` folders again, as described in that version's README. Newer-format wiring diagrams are not supported.

## Prerequisites

Python 3 and the following packages:

```
pip install -r requirements.txt
```

Google Chrome must be installed. The script also requires ChromeDriver — see [Known limitations](#known-limitations) below.

## Usage

```
./rip.py [--output <dir>] [--cache-dir <dir>] [--model <name>] [--engine <name>] [--year <yyyy>] [--choose-filters] [--all-filters] [--render-from-cache|--reindex] <doc_id> [<doc_id> ...]
```

### Arguments

| Argument | Description |
|---|---|
| `--output <dir>` | Directory to write PDFs and `index.html` into (default: `output`) |
| `--cache-dir <dir>` | Directory to store cached TOCs, HTML, and temporary downloads (default: `cache`) |
| `--model <name>` | Limit RM/BM manual pages to a specific `tocmodelname` such as `GR Corolla` |
| `--engine <name>` | Limit RM/BM manual pages to a specific engine such as `G16E-GTS` |
| `--year <yyyy>` | Limit RM/BM manual pages to one or more model years such as `2025` |
| `--choose-filters` | Prompt again for RM/BM filter selection even if a saved choice already exists |
| `--all-filters` | Run non-interactively with no RM/BM filtering and fetch all available content |
| `--render-from-cache` | Render missing PDFs from cached HTML and rebuild indexes without logging in |
| `--reindex` | Rebuild indexes from cached TOCs without downloading or rendering |
| `EM…` | Electrical wiring diagram ID (both the original and the newer format are supported; see [Electrical wiring diagrams](#electrical-wiring-diagrams)) |
| `RM…` | Repair manual ID |
| `BM…` | Collision repair manual ID |

### Example

```
./rip.py RM3560U BM3560U --output "/Users/you/Documents/GR Corolla Service Manual"
```

Filter to a specific model directly:

```
./rip.py --model "GR Corolla" RM3560U
```

The script will open Chrome, navigate to TIS, and pause for you to log in. Press Enter when ready.

If Toyota expires the session mid-run, the script now retries once automatically. If TIS still shows the login page, it will pause again so you can reauthenticate in the same Chrome window and continue.

If you do not pass filters directly, the script will read the TOC metadata, show the available models, engines, and years, and ask you to choose one, some, or all. It also suggests when each filter is likely useful. That selection is saved per document and reused on later runs so resume picks up the same choice automatically.

If you want to skip prompts entirely and fetch everything, use:

```
./rip.py --all-filters RM3560U
```

Recovery examples:

```
./rip.py --render-from-cache RM3560U BM3560U
./rip.py --reindex RM3560U BM3560U
./rip.py --choose-filters RM3560U
```

## Electrical wiring diagrams

> **Note:** support for the newer format is experimental and untested. See [Status of recent changes](#status-of-recent-changes).

Toyota publishes wiring diagrams (`EM…` IDs) in two formats. The script checks which one a document uses and handles it automatically:

- **Original format** — each diagram is available as a PDF. The script downloads the `system`, `routing`, and `overall` diagrams and saves them to the output directory as `<fig> <name>.pdf`.
- **Newer format** (used for more recent models) — diagrams are published as compressed SVG files (`.svgz`), often split into several parts per diagram. The script downloads the `system` and `routing` diagrams using your logged-in browser session and saves them to the **cache directory** as `<cache>/<EM id>/<system|routing>/<part>.svgz`. These files are not converted to PDF, and an empty folder is created for them in the output directory. You can open `.svgz` files directly in most web browsers or in a vector editor such as Inkscape.

The script prints `Detected new EWD format for <EM id>` when it uses the newer format.

## Output structure

Repair and collision manuals:

```
<output>/
  <doc_id>/
    <filter selection>/
      index.html
      html/
        <TIS Page Id>.html
      pdf/
        <TIS Page Id>.pdf
```

For example:
```
GR Corolla Service Manual/
  RM3560U/
    models_GR Corolla__engines_G16E_GTS__years_2025/
      index.html
      html/
        RM100000002QJU4.html
      pdf/
        RM100000002QJU4.pdf
```

> **Note:** this single-folder layout is experimental and untested. See [Status of recent changes](#status-of-recent-changes).

PDFs are stored in one folder and named by TIS page ID, which keeps file paths short. Open `index.html` to browse the manual by section and title, with links to the HTML and PDF of each page.

> **Upgrading from an earlier version:** older versions saved PDFs in nested `<Section>/<Subsection>/<Page Title>.pdf` folders. Those files aren't reused. Re-running renders the PDFs again into the single `pdf/` folder from the cached HTML, without downloading the pages again. You can delete the old nested folders afterwards.

Wiring diagrams (original format):

```
<output>/
  <EM id>/
    system/
      <fig> <name>.pdf
    routing/
      ...
    overall/
      ...
```

Intermediate HTML files, `toc.xml`, and temporary downloads are cached under the cache directory so re-runs skip already-downloaded pages. Output HTML, PDFs, and the generated `index.html` are written under the output directory.

## Known limitations

### Chrome path is hardcoded

The script assumes Chrome is installed at:
```
/Applications/Google Chrome.app/Contents/MacOS/Google Chrome
```
This is used for headless PDF rendering, and should work as is for macOS. If Chrome is installed elsewhere (e.g. on Linux or Windows), edit the path in `make_pdf()` near the bottom of `rip.py`.

macOS example:
```python
def make_pdf(src, dest):
    subprocess.run(["/Applications/Google Chrome.app/Contents/MacOS/Google Chrome", ...])
```

Windows example:
```python
def make_pdf(src, dest):
    subprocess.run([r"C:\Program Files\Google\Chrome\Application\chrome.exe", ...])
```

Since the backslash is an escape character in Python, for Windows paths you can either use the `r` raw string prefix and enter the path exactly as displayed in Windows (as in the example above), or use forward slashes as Python will accept this on Windows.

### Newer-format wiring diagrams are not converted to PDF

For wiring diagrams in the newer format, the script saves the `.svgz` files to the cache directory and doesn't make PDFs. It also doesn't download the `overall` diagrams for this format. See [Electrical wiring diagrams](#electrical-wiring-diagrams).

### ChromeDriver version must match Chrome

`webdriver-manager` automatically downloads the matching ChromeDriver at runtime. If you see a `SessionNotCreatedException` mentioning a version mismatch, it means the auto-downloaded driver doesn't match your installed Chrome version. Try updating Chrome to the latest version and re-running.

### TIS subscription required

You must have an active Toyota TIS subscription. The script pauses at login so you can authenticate in the browser window it opens.

## Notes

- A `user-data` Chrome profile is saved locally so the browser remembers your TIS login session between runs.
- The cache directory stores temporary downloads plus cached TOCs and HTML, and is cleared only for the temporary download staging area on each run.
- Generated manual caches and `output/` are ignored by git.
- The cert warning (`Error parsing certificate`) printed during headless PDF rendering is harmless.
- Pages are read and written as UTF-8, so titles with characters such as `Ω` or non-breaking spaces work on Windows as well as macOS.
- The Chrome profile and PDF output paths are resolved to absolute paths, so Chrome finds them wherever it starts from.
- Document IDs (e.g. `RM3560U`, `BM3560U`) can be found in the TIS URL when browsing a manual.
