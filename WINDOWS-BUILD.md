# Windows build (cool-retro-term + ConPTY + retroplay)

All sources are inline (no submodules): qmltermwidget is already patched for Windows (lib/Pty_win.*, lib/winposix.h),
KDSingleApplication is included, retroplay/ is the local-album player.

1. New GitHub repo -> upload this folder's contents (keep the hidden .github folder).
2. Actions -> "Windows" -> Run workflow.
3. Download artifact cool-retro-term-windows, unzip, run: retro-player.bat "D:\Music"
   (cool-retro-term.exe alone opens PowerShell.)

Untested: first run may show compile errors; paste the Actions log.
