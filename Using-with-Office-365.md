### Minimum requirement: version 2.0.0


The setup needed to be done in two section, 
1. Azure web portal
2. Powershell

## Azure web portal
1. #### Register app in azure

 ![Screenshot from 2023-12-04 17-12-11](https://github.com/Molnix-open-source/BouncedMailManager/assets/15659965/ff71aacb-ea6b-424b-9ecd-b576134be470)

2. #### Setup Permissions, Click on `API permissions` -> `APIs my organization uses` tab -> serach `Office 365 Exchange Online` -> `Application permissions` -> `IMAP.AccessAsApp`

![Screenshot from 2023-12-04 17-20-23](https://github.com/Molnix-open-source/BouncedMailManager/assets/15659965/9fa418ea-d3b2-488c-a35f-b043709bc458)


3. #### `Grant admin consent` by clicking the button

![Screenshot from 2023-12-04 17-21-44](https://github.com/Molnix-open-source/BouncedMailManager/assets/15659965/ecd44fa4-0599-42ab-a0db-0db1043ca3bf)

4. ### Create app secret. Once created, Copy the value as it shows only once.

![Screenshot from 2023-12-04 17-25-49](https://github.com/Molnix-open-source/BouncedMailManager/assets/15659965/3cf2b84e-7337-4475-99cf-f5fb882d204a)

## Powershell

Run these commands in powershell in order one by one. Remember to replace values for `$AppId` with `Application (client) ID`, `$TenantId` with `Directory (tenant) ID`. These can be found in the app page in azure web. `Your email ID` with the mailbox email you grant access to.

```powershell

Install-Module -Name AzureAD
Install-Module -Name ExchangeOnlineManagement


$AppId = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
$TenantId = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"

Import-module AzureAD
Connect-AzureAd -Tenant $TenantId

($Principal = Get-AzureADServicePrincipal -filter "AppId eq '$AppId'")
$PrincipalId = $Principal.ObjectId


$DisplayName = "Bounce manager IMAP Access"

Import-module ExchangeOnlineManagement
Connect-ExchangeOnline -Organization $TenantId

New-ServicePrincipal -AppId $AppId -ServiceId $PrincipalId -DisplayName $DisplayName

Add-MailboxPermission -User $PrincipalId -AccessRights FullAccess -Identity "Your email ID"
```
Usage
```php
use Molnix\BouncedMailManager\BounceManager;
use Molnix\BouncedMailManager\Clients\O365;

$manager = new BounceManager();
$manager->setClient(new O365('wind@example.com', $tenant_id, $client_id, $client_secret));
$manager->get();
```