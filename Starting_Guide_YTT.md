# YT Transcriber — Starting Guide

Downloads YouTube transcripts and metadata. Each video produces three files: Markdown (`.md`), Word (`.docx`) and JSON (`.json`).

Written 2026-11-08. Supersedes `GettingStarted_old.md` (that file described a different tool, "YT Recorder").

---

## Locations

| What | Path |
|---|---|
| App | `~/Organic_Apps/yt_transcriber` |
| Output | `~/Claude/024_YT_TRANSCRIPTIONS/{Author}/` |
| Config | `~/Organic_Apps/yt_transcriber/config/settings.json` |
| Repo | `github.com/gxwechsler/yt-transcriber` |

---

## Requirements

- Python 3.11+ with `streamlit`, `pandas`, `python-docx`, `yt-dlp`
- Deno (`brew install deno`), which yt-dlp needs for some extractions

**Recommended Python: the app's venv** at `~/Organic_Data/venvs/yt_transcriber`. It has all four packages (streamlit 1.67.0 and pandas 3.1.1 were installed and tested on 2026-11-08).

If the venv is ever rebuilt, reinstall with:

```bash
~/Organic_Data/venvs/yt_transcriber/bin/pip install streamlit pandas python-docx
~/Organic_Data/venvs/yt_transcriber/bin/pip install -U "yt-dlp[default]" --pre
```

Fallback: the miniconda Python (`~/miniconda3/bin/streamlit`) also has everything.

---

## Start the web UI

```bash
cd ~/Organic_Apps/yt_transcriber
~/Organic_Data/venvs/yt_transcriber/bin/streamlit run yt_transcriber_ui.py
```

Open **http://localhost:8501**. Use plain `http`. An `https://` address will not load, because Streamlit does not serve TLS.

Stop it with `Ctrl+C` in the terminal.

---

## Using the UI

1. **Paste URLs.** One or several, up to 10.
2. **Fetch Metadata.** Pulls title, channel and date through yt-dlp.
3. **Review the table.** Edit Author, Topic and Year. Uncheck a row to skip it.
4. **Save.** Writes the files.

Files are saved to `{output_base}/{Author}/{Author}_{Topic}_{Year}.{md,docx,json}`. The folder is named after the **Author you typed**, so look inside author subfolders, not at the top level of `024_YT_TRANSCRIPTIONS`.

---

## Command line (no browser)

```bash
cd ~/Organic_Apps/yt_transcriber
~/Organic_Data/venvs/yt_transcriber/bin/python cli.py <url> [url2 url3 ...]
~/Organic_Data/venvs/yt_transcriber/bin/python cli.py --from-file urls.txt
~/Organic_Data/venvs/yt_transcriber/bin/python cli.py <url> --author "Name" --topic "Subject" --year "2024"
~/Organic_Data/venvs/yt_transcriber/bin/python cli.py <url> --output-dir ~/transcripts
```

---

## Configuration

`config/settings.json`:

```json
{
    "output_base": "~/Claude/024_YT_TRANSCRIPTIONS",
    "filename_max_length": 50,
    "supported_formats": ["md", "docx", "json"],
    "batch_max_size": 10,
    "include_links_default": true,
    "subfolder_by": "author"
}
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Page does not load at `https://localhost:8501` | Use `http://`. |
| `No module named streamlit` | Wrong Python. Use the venv's `bin/streamlit` shown above. |
| "No supported JavaScript runtime" | `brew install deno` |
| "SABR streaming" or format errors | `pip install -U "yt-dlp[default]" --pre` |
| Saved `.md` is only a few hundred bytes | The video has no English auto-generated subtitles. This often happens with non-English videos. The file holds metadata but no transcript. |
| Saved files are not visible | Check the author subfolder, and sort the folder by date modified. |

---

## Project layout

```
yt_transcriber/
├── config/settings.json     runtime configuration
├── src/core/                models, downloader (yt-dlp), writers (md/docx/json)
├── src/utils/filename.py    filename and path building
├── docs/                    architecture.md, SESSION_CONTEXT.json
├── yt_transcriber_ui.py     Streamlit entry point
├── cli.py                   command-line entry point
├── requirements.txt
└── GOVERNANCE.md            Architexture governance rules
```

Full detail is in the app folder's `README.md` and `docs/architecture.md`.
