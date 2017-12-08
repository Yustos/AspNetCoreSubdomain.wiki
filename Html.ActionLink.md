Rendering anchor tag is easy and does not require any extra work.

```csharp
@Html.ActionLink("Home index", "Home index", "Home", "Index", new { tenant = "mycompany" }, null)
```

Will render

```html
<a href="/">Home index</a>
```
if your host is `http://mycompany.localhost:54575`

or

```html
<a href="http://mycompany.localhost:54547">Home index</a>
```

when current host is different.