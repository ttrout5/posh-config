Set-Content "$env:USERPROFILE\posh-config\README.md" @'
# trout.omp.json

Custom Oh My Posh theme for PowerShell 7, designed for Git-heavy workflows and system diagnostics.

## Features

- 🧠 Git status (branch, changes, upstream)
- 📁 Full path display
- ⏱️ Execution time (threshold: 500ms)
- 🔋 Battery status with icons and percentage
- 🕒 Current time (HH:mm:ss)
- ❯ Prompt symbol
- 💻 Session info

## Usage

Add this to your PowerShell profile:

```powershell
oh-my-posh init pwsh --config "$env:USERPROFILE\posh-config\trout.omp.json" | Invoke-Expression