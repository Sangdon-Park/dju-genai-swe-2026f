# Gemini API Key

Use a **personal Gmail account** for the Gemini API exercises. **Do not use a Daejeon University Google Workspace account**; organization policy can prevent key creation or change access during the semester.

## 1. Create the key

1. Sign in to [Google AI Studio](https://aistudio.google.com/) with your personal Google account.
2. Open the [API Keys page](https://aistudio.google.com/apikey).
3. Select **Create API key**, select or create the personal Google Cloud project requested by the page, and copy the new key.
4. Store the key securely. Treat it like a password.

Google's current [Gemini API key guide](https://ai.google.dev/gemini-api/docs/api-key) is the authoritative reference if the interface changes.

## 2. Set `GEMINI_API_KEY`

### Windows

1. Open the Start menu and search for **Edit environment variables for your account**.
2. Under **User variables**, choose **New**.
3. Set the variable name to `GEMINI_API_KEY`, paste the key as the value, and save.
4. Close and reopen PowerShell and VS Code.

Verify that the variable exists without printing its secret value:

```powershell
if ($env:GEMINI_API_KEY) { "GEMINI_API_KEY is set" } else { "GEMINI_API_KEY is missing" }
```

### macOS

Add the following line to `~/.zshrc`, replacing the example value with your key:

```bash
export GEMINI_API_KEY="PASTE_YOUR_KEY_HERE"
```

Reload the shell and verify that the variable exists without printing it:

```bash
source ~/.zshrc
if [[ -n "$GEMINI_API_KEY" ]]; then echo "GEMINI_API_KEY is set"; else echo "GEMINI_API_KEY is missing"; fi
```

## 3. Make a minimal test request

Install the current Google Gen AI SDK:

```text
python -m pip install --upgrade google-genai
```

On macOS, use `python3 -m pip` if needed. Save this as `gemini_check.py` outside any submitted assignment or run it interactively:

```python
from google import genai

client = genai.Client()
response = client.interactions.create(
    model="gemini-3.6-flash",
    input="Reply with exactly: Gemini API is ready.",
)
print(response.output_text)
```

Run it:

```text
python gemini_check.py
```

The client reads `GEMINI_API_KEY` from the environment; the key does not belong in the Python file.

## Security Rules

- Never paste an API key into source code, a notebook, an issue, or a chat transcript.
- Never commit an API key, `.env` file, or credential file to Git.
- Before every push, inspect `git status` and `git diff --staged`.
- If a key is exposed, revoke it in Google AI Studio immediately, create a replacement, and update the environment variable.
