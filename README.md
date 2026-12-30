# Blazor Web Worker Helper

> [!WARNING]
> **This project is deprecated and no longer maintained.**
> It targets .NET 5. It relies on `IJSUnmarshalledRuntime`, which Microsoft has made obsolete. Do not use it with .NET 9 and later.

Use [.NET on Web Workers](https://learn.microsoft.com/aspnet/core/blazor/blazor-with-dotnet-on-web-workers) instead (.NET 10+).

The original documentation is below, for reference.

---


![](https://placehold.it/15/ffffff/000000?text=+)  

![](https://placehold.it/15/4747d1/000000?text=+) 
If you like my blazor works and want to see more open sourced repos please support me with [paypal donation](https://www.paypal.me/VakhtangiAbashidze/10)
![](https://placehold.it/15/4747d1/000000?text=+) 

![](https://placehold.it/15/00e600/000000?text=+) 
Please send [email](mailto:VakhtangiAbashidze@gmail.com) if you consider to **hire me**.
![](https://placehold.it/15/00e600/000000?text=+)     


![](https://placehold.it/15/ffffff/000000?text=+)  


This repo contains pure Web Worker library for blazor, you can work with **dedicated** or **shared** web workers.

Helper is available on [nuget](https://www.nuget.org/packages/BlazorWebWorkerHelper/)

For install use command - **Install-Package BlazorWebWorkerHelper**

After installing package please add bellow script to your index.html

```
<script src="_content/BlazorWebWorkerHelper/BwwJsInterop.js"></script>
```

You can use web worker in blazor easy and convenient way using this library.


For example this helper was used for **dedicated** web worker [here](https://lupblazordemos.z13.web.core.windows.net/DedicatedWebWorkerPage)
and for **shared** web worker [here](https://lupblazordemos.z13.web.core.windows.net/SharedWebWorkerPage)


You can see code for dedicated [here](https://github.com/Lupusa87/LupusaBlazorProjects/blob/master/BlazorApp1/Pages/DedicatedWebWorkerPage.cshtml) and for shared [here](https://github.com/Lupusa87/LupusaBlazorProjects/blob/master/BlazorApp1/Pages/SharedWebWorkerPage.cshtml)

