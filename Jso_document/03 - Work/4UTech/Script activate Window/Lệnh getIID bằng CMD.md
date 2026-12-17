```powershell
(Get-WmiObject -query 'select * from SoftwareLicensingProduct where PartialProductKey <> null and ApplicationId = "55c92734-d682-4d71-983e-d6ec3f16059f"').OfflineInstallationId
```

