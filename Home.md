# ASP.NET Core MVC Cheat Sheets
| Title    | Remark  |
| --------------| -----|
| [Basic](https://github.com/potatoscript/asp.net.core.mvc/wiki/Basic)| Introduction to Core MVC concept|
| [Calling Method from View](https://github.com/potatoscript/asp.net.core.mvc/wiki/Call-Method-from-View)| |
| [Chart](https://github.com/potatoscript/asp.net.core.mvc/wiki/Chart)| |
| [Create new Data](https://github.com/potatoscript/asp.net.core.mvc/wiki/Create-Data)| Insert data into Database and display it in the View|
| [DbContext](https://github.com/potatoscript/asp.net.core.mvc/wiki/DbContext)| Connect to SqlDatabase|
| [Deploy or Publish and Error Handler](https://github.com/potatoscript/asp.net.core.mvc/wiki/Deploy-Publish)| Deploy and Host ASP.NET CORE Application on IIS|
| [Drop Down List](https://github.com/potatoscript/asp.net.core.mvc/wiki/DropDownList)||
| [Font Awesome](https://github.com/potatoscript/asp.net.core.mvc/wiki/Font-Awsome)|https://fontawesome.com/|
| [Get current user Identity](https://github.com/potatoscript/asp.net.core.mvc/wiki/Get-Current-User-Identity)||
| [Get data from appsettings.json](https://github.com/potatoscript/asp.net.core.mvc/wiki/Share-Appsettings.json)||
| [GET data to Javascript](https://github.com/potatoscript/asp.net.core.mvc/wiki/Passing-Data-to-JS)| $.AJAX GET|
| [List Data](https://github.com/potatoscript/asp.net.core.mvc/wiki/List-Data)| Create a List to display data from database|
| [Login & Register Identity](https://github.com/potatoscript/asp.net.core.mvc/wiki/Login-Register)| Login and Registration Form with PostgreSQL|
| [NpgSql Database](https://github.com/potatoscript/asp.net.mvc/wiki/Connect-Database)| Connect to NpgSQL Database|
| [Pagination](https://github.com/potatoscript/asp.net.core.mvc/wiki/Pagination)| (pageSize * pageNumber)-pageSize|
| [Pagination2](https://github.com/potatoscript/asp.net.core.mvc/wiki/Pagination2)| page number and next group|
| [Passing data to View](https://github.com/potatoscript/asp.net.core.mvc/wiki/Passing-Data-to-View)| Select table get Id and display the relevant data to the View|
| [POST data from Javascript to Controller](https://github.com/potatoscript/asp.net.core.mvc/wiki/POST-Data-from-JS)| $.AJAX POST|
| [Popup Input Window](https://github.com/potatoscript/asp.net.core.mvc/wiki/Popup-Input-Window)| Show the other View in popup window|
| [RedirectToAction](https://github.com/potatoscript/asp.net.core.mvc/wiki/RedirectToAction)| go to other view|
| [Reload Index with parameter](https://github.com/potatoscript/asp.net.core.mvc/wiki/Reload-Index)| Reload Index from Javascript|
| [Return](https://github.com/potatoscript/asp.net.mvc/wiki/Return)| Return to other view after http post or get |
| [SelectItemList](https://github.com/potatoscript/asp.net.core.mvc/wiki/SelectItemList)| how to set default value|
| [Search Content](https://github.com/potatoscript/asp.net.core.mvc/wiki/Search-Content)| how to filter list content by search key|
| [Upload & Download File](https://github.com/potatoscript/asp.net.core.mvc/wiki/Upload-Download-File)| |
| [Validation](https://github.com/potatoscript/asp.net.mvc/wiki/Validation)| Check the input text value |
| [Web.config file](https://github.com/potatoscript/asp.net.core.mvc/wiki/Web-config-file)| Create Web config to set maxQueryString |
| Read values from local.settings.json| `Environment.GetEnvironmentVariable("AzureWebJobsStorage")` |
| [Json data handling](https://github.com/potatoscript/asp.net.core.mvc/wiki/json-data-handling)| Check double data example |
| [MemoryStream](https://github.com/potatoscript/asp.net.core.mvc/wiki/memory-stream)| encapsulates data stored as an unsigned byte array, which can reduce the need for temporary buffers and files in an application. The current position of a stream s the position at which the next read or write operation takes place |
| [Dependency Injection](https://github.com/potatoscript/asp.net.core.mvc/wiki/Dependency-Injection)| https://youtu.be/YR6HkvNBpX4 |
| [Dictionary](https://github.com/potatoscript/asp.net.core.mvc/wiki/dictionary)| Create dictionary json data for vue.js front end |

1. Cannot use a lambda expression as an argument to a dynamically dispatched operation <br>
   without first casting it to a delegate or expression tree type.<br>
   - solution:
  ```cshtml
@model dynamic
@using System.Collections.Generic
@{
    var XLabels = Newtonsoft.Json.JsonConvert.SerializeObject(
        ((IEnumerable<dynamic>)Model.BarChart).Select(x => x.pic).ToList());
    var YLabels = Newtonsoft.Json.JsonConvert.SerializeObject(
        ((IEnumerable<dynamic>)Model.BarChart).Select(x => x.status).ToList());
    var YLabels_Done = Newtonsoft.Json.JsonConvert.SerializeObject(
        ((IEnumerable<dynamic>)Model.BarChart).Select(x => x.status_done).ToList());

    ViewData["Title"] = "PTRSystem";
}
  ```
2. 500 Internal Server Errors mean something wrong in the database query
  - Id overlapped
  - data type incorrect etc...
