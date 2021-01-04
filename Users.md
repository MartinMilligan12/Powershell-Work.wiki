### Lockout

`Get-aduser -properties badpwdcount, lockedout %username`

### Get User Properties
`get-aduser -filter {(name -like "g*")} | select-object name`
`get-ADUser GlenJohn -Properties *`

### Create New Users
`> 1..10 |foreach-object {new-aduser -name "Sales$PSItem" -AccountPassword (ConvertTo-Securestring -AsPlainText "password" -force) -enabled:$true}`
 
### Find Users
`get-aduser -filter {name -like "s*" -and enabled -eq "false"}`
`get list of properties get-aduser -filter {city -eq "Miami"} | get-member`
`get-aduser -f {name -like 'fpf1'}`
`get-aduser -f {name -like 'fpf*'} select samaccountname`
`get-aduser -f {name -like 'fpf*'} | select samaccountname`
 
### Get list of Attributes from search
`get-aduser -filter {city -eq "Miami"} -Properties city, department | format-table -Property name, city, department`
Can use format-list or format-table
Use the * to get all users take out the city query

### Get Users Using Filter
`Get-ADUser -Filter * -SearchBase "OU=POS,DC=domain,DC=local" -Properties Created | Select-Object Name,Created | Sort-Object Created`
`Get-ADUser -Filter * -SearchBase "OU=POS,DC=domain,DC=local" -Properties Created | Select-Object samaccountname, emailaddress, enabled | Sort-Object samaccountname | out-file pos.csv`

Get-ADUser -Filter * -SearchBase "OU=POS,DC=domain,DC=local" -Properties Created,emailaddress,msExchHomeServerName,enabled | Select-Object Name,Created,emailaddress,msExchHomeServerName,enabled | Sort-Object Created | export-csv POS.csv
 Last Logged on
Get-ADUser -Filter * -SearchBase "DC=ds,DC=acme,DC=local" -Properties Created| Select-Object samaccountname | out-file domainusers_06_06.csv


Get-ADUser -Filter * -SearchBase "DC=domain,DC=local" -Properties Created, emailaddress, lastlogondate | Select-Object samaccountname, enabled, emailaddress, lastlogondate | out-file domainusers_16_03.csv


Get-ADUser -Filter * -SearchBase "DC=domain,DC=local" -Properties Created| Select-Object samaccountname, enabled | out-file domainusers14.csv
 SMTP Address
$logfile = 'c:\psexchange\postest.log'
"Executing" > $logfile
Import-CSV C:\scripts\domainusers20-11b.csv | ForEach-Object{ 
$user = Get-ADUser -Identity $_.samaccountname -Properties *
$primarySMTPAddress = ""
$last = $user.lastlogondate
foreach ($address in $user.proxyAddresses)
{
    if (($address.Length -gt 5) -and ($address.SubString(0,5) -ceq 'SMTP:'))
    {
        $primarySMTPAddress = $address.SubString(5)
        break
    }
}
$OFS = "`r`n"
$msg = $user.name, "; ",$primarySMTPAddress,  "; ",$user.lastlogondate,  "; ",$user.city,  "; ",$user.l,  "; ",$user.co  + $OFS
Write-Host $msg
}

msNPAllowDialin
get-aduser -filter * -properties msNPAllowDialin | select name,samaccountname,msNPAllowDialin,enabled
set-aduser samaccountname -replace @{msNPAllowDialIn=$true}