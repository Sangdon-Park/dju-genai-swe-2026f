# Development Environment

The course uses Python 3.11 or later, Git, GitHub, and VS Code. Windows instructions appear first; macOS alternatives follow.

## Windows

### 1. Install and verify Python 3.11+

Install Python from [python.org](https://www.python.org/downloads/) and enable **Add Python to PATH** during installation. Open a new PowerShell window and run:

```powershell
python --version
```

The result must be Python 3.11 or later. If Windows opens the Microsoft Store or cannot find `python`, try the Python launcher:

```powershell
py --version
```

### 2. Install and configure Git

Install [Git for Windows](https://git-scm.com/download/win), open a new PowerShell window, and verify it:

```powershell
git --version
```

Check whether your identity is already configured:

```powershell
git config --global --get user.name
git config --global --get user.email
```

If either value is missing, set it to your own name and email:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### 3. Install VS Code

Install [Visual Studio Code](https://code.visualstudio.com/Download). Launch it once, then install the Microsoft **Python** extension from the Extensions view.

### 4. Clone the course repository

Choose a folder for coursework and run:

```powershell
git clone https://github.com/Sangdon-Park/dju-genai-swe-2026f.git
Set-Location dju-genai-swe-2026f
code .
```

## macOS

Install Python 3.11 or later from [python.org](https://www.python.org/downloads/macos/) and install [VS Code](https://code.visualstudio.com/Download). Git is available after installing the Xcode Command Line Tools:

```bash
xcode-select --install
```

Open a new Terminal window and verify the tools:

```bash
python3 --version
git --version
```

Configure your Git identity only if it is missing:

```bash
git config --global --get user.name
git config --global --get user.email
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Clone and open the repository:

```bash
git clone https://github.com/Sangdon-Park/dju-genai-swe-2026f.git
cd dju-genai-swe-2026f
code .
```

If the `code` command is unavailable on macOS, open VS Code, press `Command+Shift+P`, and run **Shell Command: Install 'code' command in PATH**.

## Final Check

From the repository directory, these commands should complete without errors:

```text
python --version
git status
```

On macOS, use `python3 --version` if the `python` alias is not configured.
