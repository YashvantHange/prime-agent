# Windows Setup

Prime Agent requires a bash shell on native Windows. Checked locations (in order):

1. Custom path from `~/.prime/agent/settings.json`
2. Git Bash (`C:\Program Files\Git\bin\bash.exe`)
3. `bash.exe` on PATH (Cygwin, MSYS2, WSL)

For most users, [Git for Windows](https://git-scm.com/download/win) is sufficient.

## Install

The public `curl | sh` installer is a POSIX script. Run it from Git Bash or from WSL, not from PowerShell:

```bash
curl -fsSL https://app.primeintellect.ai/prime-agent/install.sh | sh
```

WSL users can follow the Linux install path inside the distro.

## Run from source

Prime Agent requires Node.js 22.8.0 or newer. From Git Bash:

```bash
git clone https://github.com/PrimeIntellect-ai/prime-agent
cd prime-agent
npm ci
./prime-agent.sh
```

`prime-agent.sh` is a bash launcher. PowerShell cannot run it directly.

## Custom Shell Path

```json
{
  "shellPath": "C:\\cygwin64\\bin\\bash.exe"
}
```
