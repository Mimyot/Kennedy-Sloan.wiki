* On ad01-nicolas enter: Install-WindowsFeature DHCP -IncludeManagementTools
* Move to mgmt01
* Click DHCP manager and right-click on IPv4
* Enter the new scope (10.0.5.150 to 10.0.5.175)
* Then enter DNS, Router, and subnet
* Set all adapter settings to automatic
* Run an ipconfig /renew