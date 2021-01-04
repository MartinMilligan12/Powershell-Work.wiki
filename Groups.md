`get-adgroupmember test2spusers | get-aduser | select samaccountname`  
`get-adgroupmember groupname | select name`  
`Get-ADGroupMember "Dist - Finance - All Global Members" -recursive | Select-Object name`  
`get-adgroup -ldapfilter "(name=s*)" -searchbase "ou=scom,dc=well,dc=net" | select-object name`  
`get-adgroup -ldapfilter "(name=sc*)"` 
`get-adgroup scomadmins`  
`get-adgroupmember scomadmins | select-object name,sid`  
`help get-adgroup -detailed for filter options`  
 `get-adgroup -filter {(name -like "d*")} -properties * | more`  

`get-adgroup -ldapfilter "(name=s*)" -searchbase "OU=POS,DC=domain,DC=local" | select-object name`  
`get-adgroup -filter {(name -like "d*") -and (groupscope -eq "Global")} -properties * | more`  
`get-adgroup -filter {(name -like "d*") -and (groupcategory -eq "Security")} -properties * | more`  

`Get-ADGroupMember "Sakhalin" | Select-Object name | out-file "sakhalin@domain.com"`  
`get-adgroupmember test2spusers | get-aduser | select samaccountname`  
`Get-ADGroupMember "Domain Admins" -recursive | Select-Object name`  