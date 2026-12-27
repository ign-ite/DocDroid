# DocDroid

DocDroid is a Streamlit app that drafts a `README.md` for a GitHub repository or a local folder. It collects the file list and the first few hundred characters of each text file, wraps that in a prompt, and sends it to a model running locally under [Ollama](https://ollama.com/) (`deepseek-coder:6.7b-instruct`). The code being documented is never sent to a hosted LLM; the only network traffic is to GitHub, and only when you point it at a GitHub repo.

It can also compare the draft against the repo's existing README and open a pull request with the result.

## How it works

1. **Pick a source** (`app/main.py`). Two tabs: a GitHub URL, or a local directory chosen through a small file browser (`utils/directory_browser.py`) that flags folders containing things like `.git`, `requirements.txt` or `package.json`.
2. **Summarise the project** (`core/summary_build.py`). There are three paths:
   - *Git clone* (default for URLs): clones into a temp directory with GitPython, lists every `.py`, `.md` and `.txt` file, and takes the first 800 characters of each.
   - *Local directory*: the same walk over a folder on disk.
   - *GitHub API*: walks the contents API instead of cloning, looking at `.py`, `.md`, `.txt`, `.js` and `.json` files, capped at 20 files and 8,000 characters. See Limitations: this path currently sends file paths only.
3. **Fetch metadata** (`utils/github_utils.py`, API mode with a token only). Stars, forks, licence, topics, language breakdown, latest release, top five contributors, and the existing README if there is one.
4. **Build the prompt** (`core/prompt_builder.py`). One of three templates (basic, metadata-enriched, or local directory), each with a "Professional" or "Fun" tone instruction and a fixed list of sections to write.
5. **Generate** (`core/readme_gen.py`). Pipes the prompt to `ollama run deepseek-coder:6.7b-instruct` over stdin and returns stdout.
6. **Review** (`app/main.py`). Shows the raw Markdown, a rendered preview and a download button. If an existing README was found, also shows a `difflib` unified diff, a similarity ratio, and a keyword-based list of sections added.
7. **Open a PR** (optional, `utils/github_utils.py`). Creates a branch `auto-readme-<timestamp>` from the default branch, commits `README.md` to it through the contents API, and opens a pull request. Nothing is written to the default branch directly.

## Run it

Requirements: Python 3.8+, Git, and Ollama installed and running.

```bash
git clone https://github.com/ign-ite/DocDroid.git
cd DocDroid
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
ollama pull deepseek-coder:6.7b-instruct
streamlit run app/main.py
```

Streamlit prints the local URL to open. `requests` is imported by the code but not listed in `requirements.txt`; if the import fails, `pip install requests`.

### About `install.py`

`install.py` is an all-in-one installer: it pip-installs packages, installs Ollama (Homebrew on macOS, the official install script plus `sudo systemctl` on Linux, a silent installer on Windows), pulls models, and writes a `.env` and a `start.sh` / `start.bat`.

It is out of step with the app and the manual steps above are the reliable route:

- It pulls `llama3.2:3b`, `codellama:7b` and `mistral:7b`, not the `deepseek-coder:6.7b-instruct` model the app calls.
- The start script it writes runs `streamlit run main.py`; the entry point is `app/main.py`.
- The `.env` it writes is not read by anything.
- It installs `openai` and `anthropic`, which the app does not use.

## Configuration

There are no config files or environment variables. The model name is hard-coded in `core/readme_gen.py`; edit that line to use a different Ollama model.

A GitHub personal access token is needed only for API mode on private repos, metadata, existing-README comparison and PR creation. It is typed into a password field in the UI, held in memory for the session, and not written to disk. It needs read access to the repo, plus write access to contents and pull requests if you want the PR. Without a token, clone mode works on any public repo.

## Limitations

- **GitHub API mode sends no file contents.** `summarize_with_github_api` downloads each snippet but never adds it to the summary, so the model sees file paths and empty code fences. Clone mode and local mode do include contents.
- **No overall size limit in clone and local mode.** Every matching file contributes 800 characters, and the local walk does not skip `.venv`, `node_modules` or similar. On a large project the prompt will exceed what the model can read, and nothing warns you.
- **Narrow file coverage.** Clone and local mode read only `.py`, `.md` and `.txt`, so projects in other languages are described from their docs alone.
- **Generated READMEs can invent things.** The prompts ask for badges, installation steps, testing and contributing sections whether or not the project has them, and the model works from truncated snippets. Treat the output as a draft.
- **Contact details are hard-coded in the prompts.** Every template tells the model to include the original author's contact details, so they appear in READMEs generated for other people's projects.
- **The "improvements" list is a keyword check,** not a quality measure. It reports a section as "Enhanced" whenever both READMEs mention a matching word.
- **"Save to Project Directory" in the local tab does not work.** The button sits inside the Generate button's block, so clicking it reruns the page before the save executes. Use the download button.
- **No error on an empty generation.** If Ollama fails or the model is missing, the app can report success with an empty README; check the terminal running Streamlit for the Ollama error.
- **No tests,** and no `.gitignore` (compiled `__pycache__` files are committed).

## Layout

```
app/main.py                  Streamlit UI: both tabs, diff view, PR button
core/summary_build.py        Clone / GitHub API / local directory summarisers
core/prompt_builder.py       Prompt templates and tone handling
core/readme_gen.py           Calls the Ollama CLI
utils/github_utils.py        Token check, metadata, README diff, branch + PR
utils/directory_browser.py   Local folder picker and project preview
install.py                   Optional installer (see caveats above)
requirements.txt             pandas, matplotlib, streamlit, gitpython
```
