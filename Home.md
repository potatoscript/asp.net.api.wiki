# ASP.NET Web API Cheat Sheets
| Title    | Remark  |
| --------------| -----|
| [Basic](https://github.com/potatoscript/asp.net.api/wiki/Basic)| Introduction to API concept|
| [Create API Backup](https://github.com/potatoscript/asp.net.api/wiki/Create-API)|Keep for reference |
| [Create API DbContext](https://github.com/potatoscript/asp.net.api/wiki/Create-API-DbContext)| |
| [Helper Documentation](https://github.com/potatoscript/asp.net.api/wiki/Helper-Documentation)| Turn on the Helper Documentation|
| [Connect to Database SqlBuilder](https://github.com/potatoscript/asp.net.api/wiki/Controller-Service)| Controller <-> Service with Entity |
| [Passing Array Parameter](https://github.com/potatoscript/asp.net.api/wiki/Array-Parameter)| |

■ Enable CORS in ASP.NET Core API Application
 - Startup.cs add the below code in Configure method
```c#
 app.UseCors(builder =>
 {
    builder
   .AllowAnyOrigin()
   .AllowAnyMethod()
   .AllowAnyHeader();
 });
```
  - ConfigureServices method add
```c#
services.AddCors(options =>
{
   options.AddDefaultPolicy(
    builder =>
    {
       builder.WithOrigins("https://localhost:44375", "http://localhost:8081")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```
The above code tells that the API's can be accessed from any origin globally
