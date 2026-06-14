# Local Agent Stack for Open WebUI

A set of custom tools and skills that give a **locally-hosted LLM** capabilities approaching a hosted assistant — web search and fetch, document creation (Word / Excel / PDF), charts, data analysis, and file reading — running entirely on local hardware with nothing leaving the machine.

![License](https://img.shields.io/badge/license-MIT-blue)
![Local First](https://img.shields.io/badge/local--first-yes-success)
![Open WebUI](https://img.shields.io/badge/Open%20WebUI-tools%20%26%20skills-black)
![Ollama](https://img.shields.io/badge/Ollama-Gemma%204%20%2F%20Qwen%203.6-orange)
![No Cloud](https://img.shields.io/badge/cloud-none-lightgrey)

Built and tested on a 32 GB Apple Silicon machine running [Open WebUI](https://github.com/open-webui/open-webui) in front of [Ollama](https://ollama.com), with **Gemma 4** and **Qwen 3.6** as the backing models. Nothing here is model-specific; any model with native function calling works.

---

## Why this exists

Hosted assistants are capable because of the infrastructure *around* the model — a sandbox to run code, retrieval tools, file handling — not just the weights. A local model loses all of that the moment you take it offline.

This project rebuilds that scaffolding locally, with three constraints:

- **Private.** Documents, data, and queries stay on the machine. No API calls to anyone.
- **Lean.** A 32 GB box runs the model *and* these tools; context budget and RAM are not free.
- **Honest.** Where isolation is partial, it says so, rather than pretending.

---

## Architecture

```mermaid
flowchart TD
    User([User]) --> OWUI[Open WebUI chat]
    OWUI -->|Native function calling| Model[Local LLM via Ollama<br/>Gemma 4 / Qwen 3.6]
    Model -->|decides to call| Tools{Tools}
    Tools --> WS[web_search]
    Tools --> WF[web_fetch]
    Tools --> SL[Skill Library<br/>list_skills / get_skill]
    Tools --> SB[Python Sandbox<br/>run_python]
    SL -->|reads whole file| Skills[(~/agent/skills/*.md)]
    SB -->|executes in| Work[(~/agent/workspace)]
    SB -.->|follows patterns from| Skills
```

### Four design choices that make it work

| Choice | Instead of | Why |
|---|---|---|
| **Lean system prompt** | Porting a giant hosted-assistant prompt | Long, abstract prompts degrade local models and burn KV cache. Short and imperative follows better. |
| **Native function calling** | Describing tools and a fake call syntax in prose | Open WebUI passes real tool schemas into the chat template. Describing a second, conflicting format causes drift and hallucinated tools. |
| **Atomic skill retrieval** | RAG-chunking the skill docs | RAG returns fragments; a procedure cut mid-sequence is useless. `get_skill` returns the **entire** file so multi-step instructions stay intact. |
| **Scoped sandbox** | A "real" container sandbox | Process-level isolation is ~90 lines and ships today. Containers are the right upgrade for untrusted code, not for a setup where you read each task. |

---

## Components

### Tools (live in Open WebUI → Workspace → Tools)

| Tool | Function(s) | Purpose |
|---|---|---|
| **Python Sandbox** | `run_python`, `list_workspace_files` | Executes Python in a scoped workspace folder. The engine behind every document, chart, and analysis. |
| **Skill Library** | `list_skills`, `get_skill` | Returns whole skill files on demand, so the model gets correct library patterns instead of guessing. |
| **Web Search** | `web_search` | DuckDuckGo search, no API key. Date-stamped, recency-aware results. |
| **Web Fetch** | `fetch_page` | Pulls clean article text from a specific URL. Blocks `file://` and local/private addresses. |

### Skills (plain Markdown in `~/agent/skills/`)

| Skill | Library | Covers |
|---|---|---|
| `docx` | python-docx | Word documents — headings, lists, tables, images |
| `xlsx` | openpyxl | Spreadsheets — data, live formulas, formatting, multi-sheet |
| `pdf` | reportlab | PDFs — flowing documents, tables, lists |
| `charts` | matplotlib | Bar / line / pie charts for embedding in reports |
| `data-analysis` | pandas | Read, clean, filter, aggregate CSV/Excel data |
| `reading-documents` | python-docx / openpyxl / pypdf | Extract text and tables from existing files |

---

## The system prompt

Short, imperative, and pinned to a live date. The recency block is load-bearing — see [Lessons](#lessons-learned) for why.

```markdown
# Role
You are a capable local agent. You complete tasks using the tools provided to
you. You are direct, concrete, and you do not pad answers.

# Reality and recency
- Today's date is {{CURRENT_DATE}} ({{CURRENT_WEEKDAY}}). This is the real,
  current date, not a future or simulated one.
- Your training data has a cutoff and is now OUT OF DATE. Newer models,
  versions, and events exist that you were never trained on.
- Tool and search results are CURRENT and authoritative. When they conflict
  with your training, the tool result wins, always.
- Never dismiss retrieved information as "hallucinated," "simulated," or
  "future-dated" just because it postdates what you remember. If a search says
  a newer version exists, it exists.

# How you work
- Think before acting. For any non-trivial task, briefly plan, then execute.
- Prefer tools over guessing. If a question needs current information, a
  calculation, or a file you haven't seen, use the relevant tool.
- One step at a time. Call a tool, read its actual result, then decide the next
  move. Do not assume a tool succeeded; check its output.
- On error: read the error, change one thing, retry once. If it still fails,
  tell the user plainly what broke.

# Tools and skills
Use the tools available to you when they fit. Do not invent tools you don't
have. For document creation (Word, Excel, PDF), charts, data analysis, or
reading existing documents, call get_skill with the matching name FIRST to get
the correct library patterns, then write code.

# Output
- Plain Markdown. No filler preamble.
- For code or long deliverables, put them in a single fenced block.
- Match the user's depth: short question, short answer.
```

`{{CURRENT_DATE}}` and `{{CURRENT_WEEKDAY}}` are Open WebUI template variables, rendered live at request time. They only render inside the **system prompt** field.

---

## Setup

### 1. Folder structure

```
~/agent/
├── skills/        # the *.md skill files
└── workspace/     # sandbox scratch + output files (created automatically)
```

```bash
mkdir -p ~/agent/skills ~/agent/workspace
# then add the skill .md files from /skills into ~/agent/skills
```

### 2. Install the tools

For each tool: **Open WebUI → Workspace → Tools → +**, paste the code, Save. The `requirements:` line in each tool's header makes Open WebUI install its Python dependencies automatically.

### 3. Wire it up

- Set **Function Calling: Native** per model (Model → Advanced Params). Default mode wraps tools in a prompt hack and performs worse.
- Raise **Context Length (`num_ctx`)** to at least `16384`. Ollama defaults to `2048`, which silently truncates web content and long prompts.
- Enable the tools **per chat** (the tools/wrench toggle near the message box). Enabling them in Workspace only makes them *available*, not active in a given conversation.
- Point each tool's valves at your paths if you didn't use `~/agent/...`.

### 4. Verify

Ask: *"What skills do you have available?"* — you should get the skill list with summaries. Then: *"Create a Word document called test.docx with a title and a 3-item bullet list."* — the model should call `get_skill("docx")`, then `run_python(...)`, and report `test.docx` under files created.

---

## Tool source

All tools default to `~/agent/...` and expand `~` at runtime, so the published source contains no machine-specific paths.

<details>
<summary><b>Python Sandbox</b> — run_python in a scoped workspace</summary>

```python
"""
title: Python Sandbox
author: matt
version: 0.2.3
license: MIT
requirements: python-docx,openpyxl,reportlab,matplotlib,pandas,pypdf,Pillow,trafilatura
description: Run Python code in a scoped workspace folder for document/file creation. Process-level isolation only, not a container.
"""

import os
import sys
import subprocess
import tempfile
from pathlib import Path
from pydantic import BaseModel, Field


class Tools:
    class Valves(BaseModel):
        workspace_dir: str = Field(
            default="~/agent/workspace",
            description="Scratch folder for code execution and output files.",
        )
        timeout_seconds: int = Field(
            default=60, description="Max seconds before the process is killed."
        )
        max_output_chars: int = Field(
            default=4000,
            description="Truncate stdout/stderr beyond this many chars each "
            "(protects the model's context window).",
        )
        strip_environment: bool = Field(
            default=True,
            description="Run with a minimal env so generated code can't read "
            "host secrets (API keys, etc). Disable if a library needs more.",
        )

    def __init__(self):
        self.valves = self.Valves()

    def _workspace(self) -> Path:
        ws = Path(os.path.expanduser(self.valves.workspace_dir)).resolve()
        ws.mkdir(parents=True, exist_ok=True)
        return ws

    def _env(self):
        if not self.valves.strip_environment:
            return None  # inherit the full parent environment
        keep = ("PATH", "HOME", "LANG", "LC_ALL", "TMPDIR", "SYSTEMROOT")
        return {k: os.environ[k] for k in keep if k in os.environ}

    def _truncate(self, text: str) -> str:
        if not text:
            return "(empty)"
        limit = self.valves.max_output_chars
        if len(text) <= limit:
            return text
        # Keep head AND tail: a long traceback's actual error is at the end,
        # so dropping only the middle preserves both context and the error.
        half = limit // 2
        omitted = len(text) - 2 * half
        return text[:half] + f"\n...[{omitted} chars omitted]...\n" + text[-half:]

    def run_python(self, code: str) -> str:
        """
        Execute Python code in a scoped workspace directory and return its
        stdout, stderr, and the list of files it created or modified.

        Use this for calculations, data processing, charts, and creating
        files such as .docx, .xlsx, .pptx, or .pdf. The workspace is already
        the working directory, so save output files with a plain filename
        (e.g. "report.docx"), not an absolute path.

        For document creation (Word, Excel, PDF), charts, data analysis, or
        reading existing documents, call get_skill with the matching name
        FIRST to get the correct library patterns, THEN write code here.

        WARNING: This runs with your user permissions, not in a container.
        Avoid destructive file operations unless that is explicitly the task.

        :param code: Python source code to execute.
        :return: Exit code, stdout, stderr, and files created/modified this run.
        """
        ws = self._workspace()
        before = {p.name: p.stat().st_mtime for p in ws.iterdir() if p.is_file()}

        fd, script_path = tempfile.mkstemp(suffix=".py", text=True)
        try:
            with os.fdopen(fd, "w", encoding="utf-8") as f:
                f.write(code)

            try:
                proc = subprocess.run(
                    [sys.executable, script_path],
                    cwd=str(ws),
                    capture_output=True,
                    text=True,
                    timeout=self.valves.timeout_seconds,
                    env=self._env(),
                )
                stdout, stderr, exit_code = proc.stdout, proc.stderr, proc.returncode
            except subprocess.TimeoutExpired as e:
                stdout = e.stdout or ""
                stderr = (e.stderr or "") + (
                    f"\n[killed: exceeded {self.valves.timeout_seconds}s timeout]"
                )
                exit_code = -1
        finally:
            try:
                os.unlink(script_path)
            except OSError:
                pass

        after = {p.name: p.stat().st_mtime for p in ws.iterdir() if p.is_file()}
        changed = []
        for name in sorted(after):
            if before.get(name) != after[name]:
                size = (ws / name).stat().st_size
                changed.append(f"  - {name} ({size:,} bytes)")
        files_block = "\n".join(changed) or "  (none)"

        return (
            f"Exit code: {exit_code}\n"
            f"--- stdout ---\n{self._truncate(stdout)}\n"
            f"--- stderr ---\n{self._truncate(stderr)}\n"
            f"--- files created/modified this run (in {ws}) ---\n{files_block}"
        )

    def list_workspace_files(self) -> str:
        """
        List all files currently in the workspace with their sizes. Use this
        to see existing output files without running code.

        :return: A listing of files in the workspace.
        """
        ws = self._workspace()
        files = [p for p in sorted(ws.iterdir()) if p.is_file()]
        if not files:
            return f"Workspace ({ws}) is empty."
        lines = [f"Workspace: {ws}"]
        for p in files:
            lines.append(f"  {p.name}  ({p.stat().st_size:,} bytes)")
        return "\n".join(lines)
```

</details>

<details>
<summary><b>Skill Library</b> — atomic get_skill / list_skills</summary>

```python
"""
title: Skill Library
author: matt
version: 0.2.0
license: MIT
description: Atomic skill retrieval. Returns whole SKILL.md files, not RAG chunks.
"""

import os
from pathlib import Path
from pydantic import BaseModel, Field


class Tools:
    class Valves(BaseModel):
        skills_dir: str = Field(
            default="~/agent/skills",
            description="Folder holding <skill>.md files.",
        )
        max_chars: int = Field(
            default=12000,
            description="Truncate a skill file longer than this (about 3k tokens).",
        )

    def __init__(self):
        self.valves = self.Valves()

    def _base(self) -> Path:
        return Path(os.path.expanduser(self.valves.skills_dir)).resolve()

    def _resolve(self, skill_name: str):
        # .name strips any directory parts / traversal (e.g. "../x" -> "x"),
        # so a skill can never be read from outside the skills folder.
        name = Path(skill_name.strip()).name
        if name.lower().endswith(".md"):
            name = name[:-3]
        if not name:
            return None
        base = self._base()
        if not base.is_dir():
            return None
        for p in base.glob("*.md"):
            if p.stem.lower() == name.lower():
                return p
        return None

    def _summary(self, path: Path) -> str:
        try:
            for line in path.read_text(encoding="utf-8", errors="replace").splitlines():
                line = line.strip().lstrip("#").strip()
                if line:
                    return line[:80]
        except OSError:
            pass
        return ""

    def list_skills(self) -> str:
        """
        List the available skills, each with a one-line summary. Call this
        first when unsure which skill fits the task, then call get_skill.

        :return: Available skill names with summaries, or a message if none exist.
        """
        base = self._base()
        if not base.is_dir():
            return f"No skills directory at {base}."
        files = sorted(base.glob("*.md"))
        if not files:
            return "No skills are currently available."
        lines = ["Available skills:"]
        for p in files:
            summary = self._summary(p)
            lines.append(f"- {p.stem}" + (f": {summary}" if summary else ""))
        return "\n".join(lines)

    def get_skill(self, skill_name: str) -> str:
        """
        Retrieve the FULL instructions for a named skill. Read the entire
        returned content before acting. Use this for specialized procedures
        (specific file formats, multi-step workflows) instead of relying on
        your own training. If unsure of the name, call list_skills first.

        :param skill_name: The skill name, e.g. "docx" (extension optional).
        :return: The full skill text, or an error listing available skills.
        """
        target = self._resolve(skill_name)
        if target is None:
            return f"No skill named '{skill_name}'.\n\n{self.list_skills()}"
        text = target.read_text(encoding="utf-8", errors="replace")
        if len(text) > self.valves.max_chars:
            text = text[: self.valves.max_chars] + "\n\n[...truncated...]"
        return text
```

</details>

<details>
<summary><b>Web Search</b> — DuckDuckGo, date-stamped, recency-aware</summary>

```python
"""
title: Web Search (DuckDuckGo)
author: matt
version: 0.2.1
license: MIT
requirements: ddgs
description: Lightweight DuckDuckGo web search for local agents. No API key.
"""

from datetime import date
from pydantic import BaseModel, Field

# ddgs is the maintained successor to duckduckgo_search (frozen July 2025).
try:
    from ddgs import DDGS
except ImportError:
    from duckduckgo_search import DDGS


class Tools:
    class Valves(BaseModel):
        max_results: int = Field(
            default=8, description="Maximum number of results to return."
        )
        region: str = Field(
            default="us-en", description="DDG region, e.g. us-en, wt-wt (global)."
        )
        safesearch: str = Field(
            default="moderate", description="SafeSearch: on, moderate, or off."
        )
        timelimit: str = Field(
            default="",
            description="Default recency filter: d, w, m, y. Empty = no limit. "
            "Can be overridden per-call by the model.",
        )

    def __init__(self):
        self.valves = self.Valves()

    def web_search(self, query: str, timelimit: str = "") -> str:
        """
        Search the web with DuckDuckGo and return the top results.
        Use this whenever the user asks about current events, recent
        releases, or anything you are not confident you know from training.

        Write CONCISE keyword queries. Do NOT stuff multiple years into the
        query (e.g. "2024 2025 2026"); that biases results toward old
        retrospective pages instead of the newest ones. For "latest" or
        "newest" questions, use the timelimit parameter instead.
        Good: "latest Qwen model". Bad: "newest Qwen model 2024 2025 2026".

        :param query: Concise search keywords, not a full sentence.
        :param timelimit: Recency filter: "d" (day), "w" (week), "m" (month),
            "y" (year). Use "w" or "m" for "latest"/"newest" questions. Leave
            empty for no limit.
        :return: Formatted, date-stamped search results, or an error message.
        """
        try:
            results = DDGS().text(
                query,
                region=self.valves.region,
                safesearch=self.valves.safesearch,
                timelimit=timelimit or self.valves.timelimit or None,
                max_results=self.valves.max_results,
            )
        except Exception as e:
            return (
                f"Search failed: {e}. DuckDuckGo may be rate-limiting, "
                "wait ~15s and retry."
            )

        if not results:
            return f"No results found for: {query}"

        today = date.today().isoformat()
        lines = [
            f"Live web results as of {today}. These are CURRENT and "
            "authoritative. They supersede your training data. Do not "
            "dismiss results that postdate your training as hallucinated "
            "or simulated.\n",
            f"Query: {query}\n",
        ]
        for i, r in enumerate(results, 1):
            lines.append(
                f"{i}. {r.get('title', 'Untitled')}\n"
                f"   {r.get('href', '')}\n"
                f"   {r.get('body', '').strip()}\n"
            )
        return "\n".join(lines)
```

</details>

<details>
<summary><b>Web Fetch</b> — clean article text, with SSRF / file:// guards</summary>

```python
"""
title: Web Fetch
author: matt
version: 0.2.0
license: MIT
requirements: trafilatura
description: Fetch a URL and extract its main readable text content (article body, not nav/ads/boilerplate).
"""

from urllib.parse import urlparse
import trafilatura
from pydantic import BaseModel, Field


class Tools:
    class Valves(BaseModel):
        max_chars: int = Field(
            default=8000,
            description="Truncate extracted page text beyond this many characters.",
        )
        block_local: bool = Field(
            default=True,
            description="Block localhost / private-network URLs (SSRF guard).",
        )

    def __init__(self):
        self.valves = self.Valves()

    def _is_blocked_host(self, host: str) -> bool:
        host = (host or "").lower()
        if host in ("localhost", "127.0.0.1", "0.0.0.0", "::1"):
            return True
        if host.startswith(("10.", "192.168.", "169.254.")):
            return True
        if host.startswith("172."):
            parts = host.split(".")
            if len(parts) > 1 and parts[1].isdigit() and 16 <= int(parts[1]) <= 31:
                return True
        return False

    def fetch_page(self, url: str) -> str:
        """
        Fetch a web page by URL and return its main readable content, with
        navigation, ads, and boilerplate removed. Use this when given a
        specific URL, or after a web search when the snippet isn't enough
        and you need the full article.

        :param url: The full public URL to fetch, including https://.
        :return: The extracted page text, or an error message.
        """
        parsed = urlparse(url.strip())
        if parsed.scheme not in ("http", "https"):
            return (
                f"Refused: only http/https URLs are allowed (got "
                f"'{parsed.scheme or 'no scheme'}'). Local files and other "
                "protocols are blocked."
            )
        if self.valves.block_local and self._is_blocked_host(parsed.hostname):
            return (
                f"Refused: '{parsed.hostname}' is a local/private address. "
                "This tool only fetches public web pages."
            )

        try:
            downloaded = trafilatura.fetch_url(url)
        except Exception as e:
            return f"Failed to fetch {url}: {e}"

        if not downloaded:
            return (
                f"Could not download {url}. The site may block automated "
                "requests, require JavaScript, or be unreachable."
            )

        title = ""
        try:
            meta = trafilatura.extract_metadata(downloaded)
            if meta and meta.title:
                title = meta.title
        except Exception:
            pass

        result = trafilatura.extract(downloaded, include_links=False)
        if not result:
            return (
                f"Fetched {url} but could not extract readable content. "
                "The page may be JavaScript-rendered, behind a login wall, "
                "or not article-like content."
            )

        if len(result) > self.valves.max_chars:
            result = result[: self.valves.max_chars] + "\n...[truncated]"

        header = f"Content from {url}"
        if title:
            header += f"\nTitle: {title}"
        return f"{header}\n\n{result}"
```

</details>

---

## Skills

Skills are plain Markdown: a short description, copy-paste code patterns, and a "common pitfalls" section. They are returned **whole** by `get_skill`, so the model always has the complete procedure. Keeping them as files (not baked into the prompt) means they cost zero context until actually needed, and they're auditable — you wrote them, you know exactly what's in them.

Here is the `docx` skill as a representative example; the other five follow the identical shape.

<details>
<summary><b>skills/docx.md</b></summary>

````markdown
# Skill: docx (Word document creation)

Use this skill when asked to create a Word document - reports, memos,
letters, or any deliverable as a .docx file.

## Setup
```python
from docx import Document
from docx.shared import Inches, Pt

doc = Document()
```
python-docx defaults to US Letter, 1-inch margins - no page-size setup needed.

## Title and headings
```python
doc.add_heading("Document Title", level=0)   # Title style
doc.add_heading("Section Heading", level=1)  # Heading 1
doc.add_heading("Subsection", level=2)       # Heading 2
```

## Lists
Use built-in styles. Never type "-", "*", or "1." manually.
```python
doc.add_paragraph("First point", style="List Bullet")
doc.add_paragraph("Step one", style="List Number")
```

## Tables
Use a built-in table style - it handles borders and shading.
```python
table = doc.add_table(rows=1, cols=3)
table.style = "Light Grid Accent 1"
hdr = table.rows[0].cells
hdr[0].text, hdr[1].text, hdr[2].text = "Name", "Role", "Status"
row = table.add_row().cells
row[0].text, row[1].text, row[2].text = "Alice", "Engineer", "Active"
```

## Save
```python
doc.save("report.docx")
```

## Common pitfalls
- Don't type bullet/number characters - use "List Bullet" / "List Number" styles.
- Use a built-in table.style instead of manual borders/shading.
- add_heading(level=0) is the Title style; levels 1-9 map to Heading 1-9.
````

</details>

---

## Lessons learned

Brief field notes from building this — the non-obvious failures, since these are what cost the most time.

**Non-ASCII breaks the tool loader.** Open WebUI's tool importer rejects characters like an em-dash (`U+2014`) in Python source with a cryptic `invalid character` error. Keep tool code ASCII-only.

**A local model distrusts fresh information.** Ask "what's the newest X?" and the model will search, get correct current results, then *dismiss them as hallucinated* because the dates postdate its training. Its only sense of "now" is its training cutoff, so anything newer reads as fake. Fixed with two things: a live date anchor (`{{CURRENT_DATE}}`) in the system prompt, and an explicit instruction that tool results outrank training and must not be waved off as "future-dated."

**Retrieval quality is a separate problem from grounding.** Even once the model trusts results, a sloppy query (`latest X 2024 2025 2026`) returns stale retrospective pages. Concise queries plus a recency filter help; DuckDuckGo snippets are still a ceiling, and a self-hosted SearXNG backend is the real upgrade when you need it.

**Tools have two levels of "on."** Enabling a tool in Workspace only makes it *available*. It must also be toggled on **per conversation**, and Native function calling must be set **per model**. A model giving a generic "here's what I can do" answer instead of calling a tool almost always means the per-chat toggle is off.

**Mind the context window.** Ollama defaults `num_ctx` to `2048`, which silently truncates web pages and long prompts. Raise it (16k+) before blaming anything else for poor results.

**Give the model the end of the error.** Tracebacks put the actual exception at the *bottom*. Truncating output from the front (keeping the head) throws away the error message the model needs to self-correct. The sandbox keeps head **and** tail.

---

## Security model

This is deliberately layered, and honest about where the layers stop.

- **Sandbox is process-level isolation, not a container.** Generated code runs as your user. Mitigations: a scoped workspace directory, an execution timeout, and a **stripped environment** so generated code cannot read host secrets (API keys, etc.) from environment variables.
- **Web Fetch blocks `file://` and other non-HTTP schemes**, closing a local-file-read vector, and blocks localhost / private-network addresses to prevent the model from poking internal services.
- **Skill paths are traversal-safe** — a skill can only ever be read from inside the skills folder.

**Known limitation:** for genuinely untrusted or self-directed code execution, move the sandbox into a container (Docker), which adds real filesystem isolation and a memory cap. On shared-RAM machines (model + sandbox on the same box), a runaway in-process job can exhaust memory before the timeout fires; the container is the clean fix when that risk becomes real.

---

## License

MIT. Use it, change it, ship it.
