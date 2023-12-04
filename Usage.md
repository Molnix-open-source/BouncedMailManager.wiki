- #### Create instance
```php
use Molnix\BouncedMailManager\BounceManager;
$manager = new BounceManager(
    'imap.example.com', 
    '993', 
    'wind@example.com', 
    'emailpassword', 
    string $mailbox = 'INBOX', 
    array $options = [] // extra optional options
);
```
or

```php
use Molnix\BouncedMailManager\BounceManager;
use Molnix\BouncedMailManager\Clients\ImapClient;

$manager->setClient(new ImapClient(
    'imap.example.com', 
    '993', 
    'wind@example.com', 
    'emailpassword', 
    string $mailbox = 'INBOX', 
    array $options = [] // extra optional options
));

```

or Office 365 way

```php
use Molnix\BouncedMailManager\BounceManager;
use Molnix\BouncedMailManager\Clients\O365Client;

$manager = new BounceManager();
$manager->setClient(new O365Client('wind@example.com', $tenant_id, $client_id, $client_secret));

```

- #### Change mailbox
```php 
$manager->setMailbox('OtherMailbBoxName');
```

- #### Set period of days to parse
```php 
// Use -1 for all mails.
$manager->setDaysFrom(10); // Since last 10 days
```

- #### Set how to handle processed email management. Default is to mark the mail as seen. To use delete after process:
```php 
$manager->enableDeleteMode(); // Since last 10 days
```
- #### Get data
```php 

$manager->toArray(); // Returns simple array of bounces.
$manager->get(); // Returns array of bounces objects.
```
