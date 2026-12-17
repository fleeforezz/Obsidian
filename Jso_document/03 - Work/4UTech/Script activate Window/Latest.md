```powershell

# Windows 11 Activation Assistant
# Run as Administrator

$ErrorActionPreference = "Stop"
$slmgr = "$env:windir\System32\slmgr.vbs"

function Write-Info($Message, $Color = "White") {
    Write-Host $Message -ForegroundColor $Color
}

try {
    # Administrator check
    $isAdmin = ([Security.Principal.WindowsPrincipal](
        [Security.Principal.WindowsIdentity]::GetCurrent()
    )).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

    if (!$isAdmin) {
        throw "Please run PowerShell as Administrator!"
    }

    Write-Info "`n=== Windows Activation Assistant ===" Cyan

    # Retrieve IID
    Write-Info "`n[1] Retrieving IID..." Yellow

    $output = & cscript.exe //nologo $slmgr /dti 2>&1 |
        Out-String

    $IID = $output -replace '\D', ''

    if ($IID.Length -ne 63) {
        throw "Unable to retrieve IID. Output: $output"
    }

    Set-Clipboard -Value $IID

    Write-Info "[+] IID copied to clipboard!" Green
    Write-Info "IID: $IID"

    # Input CID
    Write-Info "`n[2] Paste CID using Ctrl + V:" Yellow

    $CIDInput = Read-Host "CID"
    $CID = $CIDInput -replace '\D', ''

    if ($CID.Length -ne 48) {
        throw "Invalid CID. Expected 48 digits."
    }

    Write-Info "[+] CID validated!" Green

    # Confirmation
    $confirm = Read-Host "`nApply CID? [Y/n]"

    if ($confirm -and $confirm -notmatch '^[Yy]$') {
        Write-Info "`nCancelled." Yellow
        return
    }

    # Apply CID
    Write-Info "`n[3] Applying CID..." Yellow

    $result = & cscript.exe //nologo $slmgr /atp $CID 2>&1 |
        Out-String

    Write-Host $result

    # Verify activation
    Write-Info "`n[4] Checking activation status..." Yellow

    $status = & cscript.exe //nologo $slmgr /xpr 2>&1 |
        Out-String

    Write-Host $status

    if ($status -match 'permanently activated|đã được kích hoạt vĩnh viễn') {
        Write-Info "`n[+] Windows activated successfully!" Green
    }
    else {
        Write-Info "`n[!] Activation not confirmed. Please check status." Yellow
    }
}
catch {
    Write-Info "`nError: $_" Red
}
finally {
    Write-Host ""
    [void](Read-Host "Press ENTER to return")
}
```