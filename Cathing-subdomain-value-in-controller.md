Next thing which we want is to grab subdomain value in our controller.
```csharp
public class HomeController : Controller
{
    public IActionResult Index(string user)
    {
        return View();
    }
}
```
When user will come to our application by calling http://johndoe.localhost:54575 he will be redirected to HomeController 