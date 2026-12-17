```powershell
# Microsoft Office Activation Assistant
# Run as Administrator
# IID / CID Phone Activation

$ErrorActionPreference = "Stop"

try {
    # Administrator check
    $isAdmin = ([Security.Principal.WindowsPrincipal](
        [Security.Principal.WindowsIdentity]::GetCurrent()
    )).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

    if (!$isAdmin) {
        throw "Please run PowerShell as Administrator!"
    }

    # Locate OSPP.VBS
    $paths = @(
        "$env:ProgramFiles\Microsoft Office\root\Office16\OSPP.VBS",
        "${env:ProgramFiles(x86)}\Microsoft Office\root\Office16\OSPP.VBS",
        "$env:ProgramFiles\Microsoft Office\Office16\OSPP.VBS",
        "${env:ProgramFiles(x86)}\Microsoft Office\Office16\OSPP.VBS"
    )

    $ospp = $paths | Where-Object { $_ -and (Test-Path $_) } |
        Select-Object -First 1

    if (!$ospp) {
        throw "OSPP.VBS not found. Unsupported Office installation or path."
    }

    Write-Host "`n=== Office Activation Assistant ===" -ForegroundColor Cyan

    # Retrieve IID
	Write-Host "`n[1] Retrieving IID..." -ForegroundColor Yellow
	
	$output = (& cscript.exe //nologo $ospp /dinstid 2>&1) |
	    Out-String
	
	Write-Host $output
	
	# Extract IID after "edition:"
	$match = [regex]::Match(
	    $output,
	    '(?is)edition\s*:\s*([\d\s-]+)'
	)
	
	if (!$match.Success) {
	    throw "Unable to locate IID in OSPP output."
	}
	
	$IID = $match.Groups[1].Value -replace '\D', ''
	
	if ($IID.Length -ne 63) {
	    throw "Invalid IID length: $($IID.Length). Expected 63 digits."
	}
	
	Set-Clipboard -Value $IID
	
	Write-Host "`n[+] IID retrieved successfully!" -ForegroundColor Green
	Write-Host "[+] IID copied to clipboard!" -ForegroundColor Green
	Write-Host "IID: $IID"
    # Input CID
    Write-Host "`n[2] Paste CID using Ctrl + V:" -ForegroundColor Yellow

    $CIDInput = Read-Host "CID"
    $CID = $CIDInput -replace '\D', ''

    if ($CID.Length -ne 48) {
        throw "Invalid CID. Expected 48 digits."
    }

    Write-Host "[+] CID validated!" -ForegroundColor Green

    # Confirmation
    $confirm = Read-Host "`nApply CID? [Y/n]"

    if ($confirm -and $confirm -notmatch '^[Yy]$') {
        Write-Host "`nCancelled." -ForegroundColor Yellow
        return
    }

    # Apply CID
    Write-Host "`n[3] Applying CID..." -ForegroundColor Yellow

    $result = & cscript.exe //nologo $ospp "/actcid:$CID" 2>&1
    $result | ForEach-Object { Write-Host $_ }

    # Verify activation
    Write-Host "`n[4] Checking activation status..." -ForegroundColor Yellow

    $status = & cscript.exe //nologo $ospp /dstatus 2>&1 |
        Out-String

    Write-Host $status

    if ($status -match 'LICENSED') {
        Write-Host "`n[+] Office activated successfully!" -ForegroundColor Green
    }
    else {
        Write-Host "`n[!] Office activation not confirmed." -ForegroundColor Red
    }

    # Keep session open
    Write-Host "`nPress ENTER to close..."
    [void][Console]::ReadLine()
}
catch {
    Write-Host "`nError: $_" -ForegroundColor Red
    Write-Host "`nPress ENTER to close..."
    [void][Console]::ReadLine()
}
```