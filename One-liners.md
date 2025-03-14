### unix tail analogue
`Get-Content -Path "path\to\file" -Wait`

### Get directory size (du analogue)
`"{0} MB" -f ((Get-ChilItem 'path\to\folder' -Recurse | Measure-Object -Property Length -Sum -ErrorAction Stop).Sum / 1MB)`

### Get child name+size
`get-childitem * -exclude *.tmp, *.temp|select-object name, length`

### Get installed software list
`get-wmiobject -class win32_product -computername %compname%|select-object name >%outputfile%.txt`

### Get logged in users
`Get-WmiObject Win32_ComputerSystem -ComputerName %pcname% | Select-Object -ExpandProperty username`

### Get AD names from logins list
`get-content "%logins-list%.txt" | foreach-object {get-aduser -identity $_}|select-object name >%output_names%.txt`

### Get AD email by CN
`Get-ADObject -filter {cn -eq "username"} -properties *|Select-Object mail`

### Get AD email by FIO
`import-csv -path %fio-list%.csv|ForEach-Object{get-adobject -filter "name -like '*$($_.name)*'" -properties *}|Select-Object mail|export-csv %output%.csv`

### Get emails and FIOs by login
`Get-Content logins_list.txt | ForEach-Object {get-aduser -Identity $_ -Properties * } | Select-Object emailaddress, extensionAttribute2 | Export-Csv some\export\path\output.csv -Encoding UTF8 -Delimiter ","`
(_extensionAttribute2_ is where we store FIOs)