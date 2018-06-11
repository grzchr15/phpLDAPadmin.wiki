
How to configure for a Active Directory Domain

Unencrpyted:
$servers->setValue('server','name','someservername');
$servers->setValue('server','host','domaincontroller.example.com');
$servers->setValue('server','port',389);
$servers->setValue('server','tls',false);

Encrpyted:
$servers->setValue('server','name','someservername');
$servers->setValue('server','host','domaincontroller.example.com');
$servers->setValue('server','port',636);
$servers->setValue('server','tls',true);