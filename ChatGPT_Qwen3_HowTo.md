# https://chatgpt.com/c/692de0d1-6324-8325-bac1-7f46c1bb2f36
#
That error is simple and expected 👍
It just means **Qwen Code CLI is not installed yet**. Ollama ≠ Qwen Code.

Let’s fix it cleanly on **macOS Tahoe (M4 Max)**.

---

## 1️⃣ What is missing?

* ✅ Ollama → installed (you’re already running models)
* ❌ **Qwen Code CLI (`qwen`)** → not installed

`qwen` is a **separate CLI tool** (like `claude` or `gemini`) that talks to your model via OpenAI-compatible APIs.

---

## 2️⃣ Install Qwen Code CLI (correct way)

Qwen Code is distributed via **npm**.

### Step 1: Make sure Node.js is installed

Check:

```bash
node --version
```

If not installed (or too old), install via Homebrew:

```bash
brew install node
```

---

### Step 2: Install Qwen Code globally

```bash
npm install -g @qwen-code/qwen-code
```

This installs the `qwen` binary into your PATH.

Verify:

```bash
qwen --version
```

You should now see a version number.

If `qwen` is still “not found”, reload your shell:

```bash
exec zsh
```

---

## 3️⃣ Connect Qwen Code to Ollama (your setup)

Now redo what you tried earlier:

```bash
export OPENAI_API_KEY="ollama"
export OPENAI_BASE_URL="http://localhost:11434/v1"
export OPENAI_MODEL="qwen3-coder:30b-64k"

qwen
```

✅ This will now start **Qwen Code**, backed by your **local Ollama model**.

You’ve effectively recreated **Claude Code**, but fully local.

---

## 4️⃣ Verify it’s really using your local model

Inside the `qwen` session, try:

```text
What model are you running on?
```

You should see references to **Qwen3 Coder** and **local inference** (not OpenAI / Anthropic).

You can also force a long-context test:

```text
Summarize the following repository structure and propose refactors:
(paste a big tree)
```

If it handles tens of thousands of tokens → it’s working.

---

## 5️⃣ (Optional but recommended) Make it persistent

Instead of exporting env vars every time, add to `~/.zshrc`:

```bash
export OPENAI_API_KEY="ollama"
export OPENAI_BASE_URL="http://localhost:11434/v1"
export OPENAI_MODEL="qwen3-coder:30b-64k"
```

Reload:

```bash
source ~/.zshrc
```

Now `qwen` just works.

---

## 6️⃣ Common macOS gotchas (important)

### ❗ PATH issue (most common)

If npm installs binaries here:

```bash
/opt/homebrew/bin
```

Ensure it’s in PATH:

```bash
echo $PATH
```

If missing, add to `~/.zshrc`:

```bash
export PATH="/opt/homebrew/bin:$PATH"
```

---

## 7️⃣ What you have now (sanity check)

You now have:

* ✅ **Ollama** → model runtime
* ✅ **qwen3-coder:30b-64k** → Claude-class coding model
* ✅ **Qwen Code CLI** → agentic terminal UX
* ✅ **128 GB M4 Max** → huge context, fast iteration
* ✅ **Spec-Kit compatible** → `/speckit.*` commands will work

This is basically **Claude Code, but local and uncapped**.

---

## Next steps (I recommend)

If you want, I can next:

1. ✅ Tune **Qwen Code settings** (`~/.qwen/settings.json`) for:

   * larger diffs
   * safer refactors
   * lower hallucinations
2. ✅ Show **Spec-Kit + Qwen** exact workflow (`/speckit.plan → tasks → implement`)
3. ✅ Add **model switching**:

   * `qwen3-coder:30b-32k` (fast)
   * `qwen3-coder:30b-128k` (big jobs)

Just say which one you want next.

