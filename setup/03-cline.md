# Cline Setup for VS Code

Cline is the coding agent used for the Week 6 multi-file editing exercise.

## 1. Install Cline

1. Open VS Code.
2. Open **Extensions** with `Ctrl+Shift+X` on Windows or `Command+Shift+X` on macOS.
3. Search for **Cline** and install the extension published by Cline.
4. Open the Cline panel from the Activity Bar.

See the official [Cline installation guide](https://docs.cline.bot/getting-started/installing-cline) if the VS Code interface has changed.

## 2. Select Google Gemini

1. Open the settings in the Cline panel.
2. Set **API Provider** to **Google Gemini**.
3. Paste the Gemini API key created in [the API key guide](02-gemini-api-key.md) into **Gemini API Key**.
4. Select the Flash-family Gemini model designated for the current laboratory.
5. Save the settings.

Cline stores provider keys in the editor's credential storage. Do not add the key to repository settings, `.env` files, or source code. The official [Google Gemini provider guide](https://docs.cline.bot/provider-config/google-gemini) documents the current settings fields.

## 3. Run a safe first test

Open the cloned course repository in VS Code and send this prompt:

```text
Read README.md and reply with only the course code and instructor name.
Do not edit files or run commands.
```

Confirm that Cline returns `406323-01` and `Sangdon Park`. For later coding tasks, review Cline's proposed file edits and commands before approving them.

> **Do not use Roo Code for this course.** The Roo Code repository was archived in May 2026 and is read-only. Course instructions and support target Cline.
