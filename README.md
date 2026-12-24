# npp-rot13-decoder

I wrote this small PowerShell script to decode ROT13 strings from the Windows UserAssist registry key directly inside Notepad++ using the NppExec plugin

## How I run it in Notepad++
Open the script in Notepad++
Press F6 to open NppExec
Run powershell -ExecutionPolicy Bypass -File "$(FULL_CURRENT_PATH)"

## Registry path
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{GUID}\Count

