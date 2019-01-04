For samples definitely look at ```Samples``` project. For running it you have to correctly setup some files.
Also important thing is to **run your IDE as an Administrator**.
### C:\Windows\System32\drivers\etc\hosts
```
    127.0.0.1   subdomain1.localhost
    127.0.0.1   subdomain2.localhost
    127.0.0.1   subdomain3.localhost
    127.0.0.1   home.localhost
    127.0.0.1   test.localhost
    127.0.0.1	staticsubdomain1.localhost
    127.0.0.1	staticsubdomain2.localhost
    127.0.0.1	subdomains.page.localhost
    127.0.0.1	subdomain.forms.page.localhost
```
### {YourPath}\AspNetCoreSubdomain\src\\.vs\config\applicationhost.config
That's only needed if running with Visual Studio.
Modify section ```<bindings>``` add:
```xml
    <binding protocol="http" bindingInformation="*:54575:staticsubdomain1.localhost" />
    <binding protocol="http" bindingInformation="*:54575:staticsubdomain1.localhost" />
    <binding protocol="http" bindingInformation="*:54575:subdomain1.localhost" />
    <binding protocol="http" bindingInformation="*:54575:subdomain2.localhost" />
    <binding protocol="http" bindingInformation="*:54575:subdomain3.localhost" />
    <binding protocol="http" bindingInformation="*:54575:home.localhost" />
    <binding protocol="http" bindingInformation="*:54575:test.localhost" />
    <binding protocol="http" bindingInformation="*:54575:subdomains.page.localhost" />
    <binding protocol="http" bindingInformation="*:54575:subdomain.forms.page.localhost" />
```