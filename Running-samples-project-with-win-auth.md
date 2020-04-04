Enable windows authentications in file ```{YourPath}\AspNetCoreSubdomain\src\AspNetCoreSubdomain.Samples\Properties\launchSettings.json```:
```json
{
  "iisSettings": {
    "windowsAuthentication": true,
    "anonymousAuthentication": false,
    ...
},
```

But windows auth will work localhost, but not on subdomains. There will be infinite credentials dialog.
Try to disable loopback check: https://support.microsoft.com/en-us/help/926642/error-message-when-you-try-to-access-a-server-locally-by-using-its-fqd
