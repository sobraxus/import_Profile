Get-ChildItem -path C:\Users\$env:USERNAME\Work\import_Profile -Filter *.ps1 -Recurse | ForEach-Object {. $_.FullName}
Set-Location -Path C:\Users\$env:USERNAME\Work
Clear-Host
Write-Host "Welcome $env:USERNAME, Happy Scripting!"