# cool-retro-term for Windows (ConPTY) + retroplay

1. Fork https://github.com/Swordfish90/cool-retro-term on GitHub.
2. Copy this folder's contents into the fork root (keep `.github`, `patches`, `retroplay`, `retro-player.bat`), commit, push.
3. Actions tab -> "Windows" -> Run workflow. Download artifact `cool-retro-term-windows`.
4. Unzip, run `retro-player.bat "D:\Music"` (or `cool-retro-term.exe` for a PowerShell terminal).

The patches target submodule commits qmltermwidget 8913504 and cool-retro-term master. Untested: expect a few
compile errors on the first run; paste the Actions log and they get fixed.
