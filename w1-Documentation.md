# Configuration steps:

Open admin powershell and enter:

`Rename-Computer -NewName "w1"`

This renames the computer to "w1"

`Add-Computer -DomainName "sys265" -Credential "SYS265Admin" -Restart`

This joins the computer to the sys265.local domain, and uses the SYS265Admin account to authorize.