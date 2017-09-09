Welcome to the MVCHandlers wiki!

1. 實作IHttpHandler的Class -> RouteConstraintsSample

2. RouteConfig
加上 constraints: new { controller = "(?!^IndexB$).*" }
IndexB 是實作IHttpHandler的Class名稱

3. WebConfig
system.webServer -> handlers add 
 <add name="IndexB"
           path="IndexB"
           verb="GET,HEAD,POST"
           type="RouteConstraintsSample.HttpHandlers.IndexB, HttpHandlerForMVC"/> 
type is namespace + , + 組件名稱(ProjectName)
