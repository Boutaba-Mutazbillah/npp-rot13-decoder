# npp-rot13-decoder

I wrote this small PowerShell script to decode ROT13 strings from the Windows UserAssist registry key directly inside Notepad++ using the NppExec plugin

## Script
```powershell
function Decode-ROT13 {
    param ([string]$InputText)
    $DecodedChars = $InputText.ToCharArray() | ForEach-Object {
        $Ascii = [int]$_
        if ($Ascii -ge 65 -and $Ascii -le 90) {
            [char](65 + (($Ascii - 65 + 13) % 26))
        }
        elseif ($Ascii -ge 97 -and $Ascii -le 122) {
            [char](97 + (($Ascii - 97 + 13) % 26))
        }
        else { $_ }
    }
    return (-join $DecodedChars)
}

$EncodedPath = "HRZR_EHACNGU:P:\Cebtenz Svyrf\Abgrcnq++\abgrcnq++.rkr"
Write-Host (Decode-ROT13 -InputText $EncodedPath)
```

## How I run it in Notepad++
Open the script in Notepad++
Press F6 to open NppExec
Run powershell -ExecutionPolicy Bypass -File "$(FULL_CURRENT_PATH)"

## Registry path
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{GUID}\Count

