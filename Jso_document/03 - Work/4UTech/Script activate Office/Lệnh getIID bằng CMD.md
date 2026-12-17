```powershell
(Get-WmiObject -query 'select * from SoftwareLicensingProduct where PartialProductKey <> null and ApplicationId = "0ff1ce15-a989-479d-af46-f275c6370663"').OfflineInstallationId
```
