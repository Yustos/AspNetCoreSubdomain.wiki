Rendering anchor tag is easy and does not require any extra work.

```csharp
@Html.ActionLink("Home index", "Home index", "Home", "Index", new { tenant = "mycompany" }, null)
```

If your host is `http://mycompany.localhost:54575` will render

```html
<a href="/">Home index</a>
```

when current host is different it will render

```html
<a href="http://mycompany.localhost:54547">Home index</a>
```