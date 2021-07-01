### home

||jQuery ajax crud in asp.net core mvc|
|---|---|
| ■ [Get Method](#Get-Method)|Ajax Http GET to display the Create View in a model|
| ■ [Post Method](#Post-Method)|Ajax Http Post to post data to database and check the validation and update the database data|
| ■ [Partial view](#Partial-View)| `@await Html.PartialAsync("_List", Model);`|
| ■ [Update View onSubmit](#Update-View-onSubmit)| After submit the view will get updated without hide |

[home](#home)
### Get-Method
1. Create a form-modal in the _Layout.cshtml
```cshtml
<div class="modal" tabindex="-1" id="form-modal">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title"></h5>
                    <button type="button" class="btn-close" data-dismiss="modal" >X</button>
                </div>
                <div class="modal-body">

                </div>
            </div>
        </div>
    </div>
```
[home](#home)

2. Create a button called `Create New` in the List.cshtml with `showInPopup` onclick function
```cshtml
    <div class="row pt-4">
       <div class="col-6">
          <h2 class="text-primary">Project List</h2>
       </div>
       <div class="col-6 text-right">
          <a onclick="showInPopup('@Url.Action("Create","Project",null,Context.Request.Scheme)','Create New');" 
             class="btn btn-primary">
                <i class="fas fa-plus"></i> &nbsp; Create New
          </a>
        </div>
    </div>
```
[home](#home)

3. Create the `showInPoup()` function in your javascript file `site.js`
```js
function showInPopup(url, title) {

    var $j = jQuery.noConflict();
    
    $j.get(url, function (res) {
        $j("#form-modal .modal-body").html(res);
        $j("#form-modal .modal-title").html(title);
        $j("#form-modal").modal('show');
    });

     ///// or 
     jQuery.ajax({
        type: "GET",
        url: url,
        success: function (res) {
            jQuery("#form-modal .modal-body").html(res);
            jQuery("#form-modal .modal-title").html(title);
            jQuery("#form-modal").modal('show');

            jQuery("#duedate")
                .css({ "cursor": "pointer" })
                .datepicker({
                    dateFormat: "dd-mm-yy",
                    changeMonth: true,
                    changeYear: true,
                    showAnim: "show",
                    beforeShow: function () {
                    }
                })
        }
    })
}
```
[home](#home)

4. To hide the master layout in the popup window: type `Layout=null` in the View
```cshtml
@{
    ViewData["Title"] = "Create";
    Layout = null;
}
```
[home](#home)

### Post-Method
1. Create a Helper Class with RenderRazorViewToString Method `Helper.RenderRazorViewToString`
   - to fetch the html content of Create View
```c#
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewEngines;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
namespace TaskManagement
{
    public class Helper
    {
        public static string RenderRazorViewToString(Controller controller, string viewName, object model = null)
        {
            controller.ViewData.Model = model;
            using(var sw = new StringWriter())
            {
                IViewEngine viewEngine = controller.HttpContext.RequestServices.GetService(typeof(ICompositeViewEngine)) as ICompositeViewEngine;
                ViewEngineResult viewResult = viewEngine.FindView(controller.ControllerContext, viewName, false);
                ViewContext viewContext = new ViewContext(
                    controller.ControllerContext,
                    viewResult.View,
                    controller.ViewData,
                    controller.TempData,
                    sw,
                    new Microsoft.AspNetCore.Mvc.ViewFeatures.HtmlHelperOptions()
                    );
                viewResult.View.RenderAsync(viewContext);
                return sw.GetStringBuilder().ToString();
            }
        }
    }
}
```
[home](#home)

2. And use the helper in the Controller of Action `Create`
```c#
public IActionResult Create()
        {
            return View(new Project());
        }

        //post method
        [HttpPost] 
        // to prevent cross-site request forgery attacks. 
        //an attack in which a harmful script element, malicious commnad or code is sent from the browser of a trusted user
        [ValidateAntiForgeryToken] 
        public ActionResult Create(Project model)
        {
            if (ModelState.IsValid)  //this is used for the validation as well but in the server side
            {
                try
                {
                    Database d = new Database();
                    string sql = "INSERT INTO " + d.table + "( " +
                                    d.id + "," +
                                    d.project_name + ", " +
                                    d.pic + ", " +
                                    d.due_date + ", " +
                                    d.project_detail + " " +
                                    ")SELECT COALESCE(MAX(" + d.id + "::Integer),0)+1," +
                                    "'" + model.name + "'," +
                                    "'" + model.pic + "', " +
                                    "'" + model.duedate + "', " +
                                    "'" + model.detail + "' " +
                                    " FROM " + d.table;
                    Database db = new Database(sql);
                    db.Open();
                    db.Close();

                    // if is Valid redirect to List View with the model data from Read() Method
                    return Json(new { isValid = true, html = Helper.RenderRazorViewToString(this, "List", Read()) });
                
                }
                catch (Exception e)
                {
                    TempData["alert"] = e.Message;
                }
            }
            //return View();
            return Json(new { isValid = false, html = Helper.RenderRazorViewToString(this,"Create",model) });
        }
```
[home](#home)

3. Create the Read() Method to get the data list from the database for display in the List View (to update the list after Create new )
```c#
   public List<Project> Read()
   {
            Project list = new Project();
            Database d = new Database();
            string sql = "SELECT "+
                d.id+","+
                d.project_name + "," +
                d.pic + "," +
                d.due_date + "," +
                d.project_detail + " " +
                " FROM td_tms";
            Database db = new Database(sql);
            db.Open();
            if (db.data.HasRows)
            {
                while (db.data.Read())
                {
                    list.ProjectModel.Add(new Project
                    {
                        Id = Int32.Parse(db.data[0].ToString()),
                        name = db.data[1].ToString(),
                        pic = db.data[2].ToString(),
                        duedate = db.data[3].ToString(),
                        detail = db.data[4].ToString()
                    });
                }
            }
            db.Close();
            List<Project> model = list.ProjectModel.ToList();
            return model;
        }
```
[home](#home)

4. ANd use the jQuery for the submit At the View of `Create.cshtml`
```c#
<form asp-action="Create" onsubmit="return jQueryAjaxPost(this);" autocomplete="off">
```
[home](#home)

5. Create the JQueryAjaxPost() in the javascript file of `site.js`
```js
function jQueryAjaxPost(form) {
    try {
        jQuery.ajax({
            type: "POST",
            url: form.action,
            data: new FormData(form),
            contentType: false,
            processData: false,
            success: function (res) {
                if (res.isValid) {
                    jQuery("#view-all").html(res.html);
                    jQuery("#form-modal .modal-body").html("");
                    jQuery("#form-modal .modal-title").html("");
                    jQuery("#form-modal").modal('hide');
                } else {
                    jQuery("#form-modal .modal-body").html(res.html);
                }
            },
            error: function (err) {
                console.log(err)
            }
        })
    } catch (e) {
        console.log(e);
    }
    // to prevent default form submit event
    return false;
}
``` 
[home](#home)
### Partial-View
6. Finally create a partial for the List.cshtml view for ajax http post result inject the latest html content to it
- the List View `List.cshtml`
```cshtml
@model IEnumerable<TaskManagement.Models.Project>

<div id="view-all">
    @await Html.PartialAsync("_List", Model);
</div>  
```
- the partial view `_List.cshtml` : it is for the onload data listing purpose not for updating data in Create, Edit and Delete
```cshtml
@model IEnumerable<TaskManagement.Models.Project>

<div class="container p-3">
    <div class="row pt-4">
        <div class="col-6">
            <h2 class="text-primary">Project List</h2>
        </div>
        <div class="col-6 text-right">
            <button onclick="showInPopup('@Url.Action("Create","Project",null,Context.Request.Scheme)','Create New');"
                    class="btn btn-primary">
                <i class="fas fa-plus"></i> &nbsp;Create New
            </button>
        </div>
    </div>
    <br /><br />
    @if (Model.Count() > 0)
    {
        <table class="table" id="table_data">
            <tr>
                <th>Project Name</th>
                <th>Person in Charge</th>
                <th>Due Date</th>
                <th>Remark</th>
                <th></th>
            </tr>
            @foreach (var item in Model)
            {
                if (item.pic != null)
                {
                    <tr>
                        <td width="20%"> @item.name</td>
                        <td width="20%"> @item.pic</td>
                        <td width="20%"> @item.duedate</td>
                        <td width="40%"> @item.detail</td>
                        <td class="text-center">
                            <div class="w-75 btn-group" role="group">
                                <a style="height:35px" 
                                            onclick="showInPopup('@Url.Action(
                                                               "Edit",     //ActionView
                                                               "Project",  //Controller
                                                               new { id = item.Id },Context.Request.Scheme)',  //parameter for passing
                                                     'Edit');" 
                                 class="btn btn-light">
                                    <i class="fas fa-edit"></i> 
                                </a>
                                <a style="height:35px" asp-controller="Project" asp-action="Delete"
                                   asp-route-confirm="true"
                                   asp-route-Id="@item.Id"
                                   onclick="return confirm('Delete it ?')" class="btn btn-danger mx-2">
                                    <i class="fas fa-trash-alt"></i> 
                                </a>
                            </div>
                        </td>
                    </tr>
                }
            }
        </table>
    }
</div>
```
[home](#home)
### Update-View-onSubmit
```cshtml
<form id="myForm" method="post" asp-action="Upload" onsubmit="return jQueryAjaxPostUpload(this);">
    <input style="display:none" name="taskname" value=@ViewBag.taskname />
    <div class="form-group" row>
        <h3 class="text-info pl-3">Upload Documents :</h3>
        <input style="display:none" name="taskname" value=@ViewBag.taskname />
    </div>
    <input asp-for="MyFile" />
    <input type="submit" />
</form>

// you can put multiple <form> in one html page
// the asp-route or name item must inside the <form> tab

<form id="myForm" method="post"
   asp-action="DeleteFile"
   asp-route-confirm="true"
   onsubmit="return jQueryAjaxPostUpload(this);">
   <input style="display:none" asp-for="doc" value="@data[i]" />
   <input style="display:none" name="taskname" value=@ViewBag.taskname />
   
   <input type="submit" onclick="return confirm('Delete it?');" />
   <!-- or you can use <button> so that you can use image or icon -->
   <button type="submit" style="height:25px;width:25px;" 　
         onclick="return confirm('Delete it?');"
         class="btn btn-light">
         <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" style="margin-left:-10px;margin-top:-15px"
             fill="currentColor" class="bi bi-trash" viewBox="0 0 16 16">
            <path d="M5.5 5.5A.5.5 0 0 1 6 6v6a.5.5 0 0 1-1 0V6a.5.5 0 0 1 .5-.5zm2.5 0a.5.5 0 0 1 .5.5v6a.5.5 0 0 1-1 0V6a.5.5 0 0 1 .5-.5zm3 .5a.5.5 0 0 0-1 0v6a.5.5 0 0 0 1 0V6z" />
            <path fill-rule="evenodd" d="M14.5 3a1 1 0 0 1-1 1H13v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V4h-.5a1 1 0 0 1-1-1V2a1 1 0 0 1 1-1H6a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1h3.5a1 1 0 0 1 1 1v1zM4.118 4 4 4.059V13a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1V4.059L11.882 4H4.118zM2.5 3V2h11v1h-11z" />
        </svg>
    </button>   

</form>
```
```c#
[Authorize]
        public IActionResult Upload(String taskname)
        {
            // must replace the blank to something 
            string name = taskname.Replace(" ", "_");
            ViewBag.taskname = name;

            UploadModel model = new UploadModel();
            Constant d = new Constant();
            string sql = "SELECT " + d.doc + " FROM " + d.tableDoc;
            sql += " WHERE " + d.taskname + " = '" +  name + "' ";
            sql += " ORDER BY " + d.doc + " ";

            Database db = new Database(sql, _server);

            if (db.data.HasRows)
            {
                while (db.data.Read())
                {
                   model.ListFile.Add(db.data[0].ToString().Trim());
                }
            }
            db.Close();

            ViewData["File"] = model.ListFile;

            return View(new UploadModel());
        }

        [HttpPost]
        public IActionResult Upload( String taskname, UploadModel model)
        {
           String SavePath = Path.Combine(Directory.GetCurrentDirectory(), "wwwroot/doc", taskname + "_" + model.MyFile.FileName);
           using (var stream = new FileStream(SavePath, FileMode.Create))
           {
              model.MyFile.CopyTo(stream);
           }
           return Json(new { isValid = true });
        }

[HttpPost]
        public IActionResult DeleteFile(
            bool confirm,
            String taskname,
            String doc
        )
        {
           if (ModelState.IsValid && confirm == true)
           {
                //Build the File Path
                String ReadPath = Path.Combine(Directory.GetCurrentDirectory(),
                    "wwwroot/doc", taskname+"_"+doc);

                //Delete the file
                if (System.IO.File.Exists(ReadPath))
                {
                    System.IO.File.Delete(ReadPath);

                    Constant d = new Constant();
                    string sql = "DELETE FROM " + d.tableDoc;
                    sql += " WHERE " + d.taskname + "= '" + taskname + "' ";
                    sql += " AND " + d.doc + "= '" + doc + "' ";
                    Database db = new Database(sql, _server);
                    db.Close();

                    return Json(new { isValid = true });
                }
            }
            return Json(new { isValid = false });
        }
```
```javascript
function jQueryAjaxPostUpload(form) {
    try {
        jQuery.ajax({
            type: "POST",
            url: form.action,
            data: new FormData(form),
            contentType: false,
            processData: false,
            success: function (res) {
                if (res.isValid) {
                    ////// this will review the popup window with updated data list
                    showInPopup(urlx,'Upload & Download Document');
                } else {
                    alert("Exiting File");
                    jQuery("#form-modal .modal-body").html(res.html);
                }

            },
            error: function (err) {
                console.log(err);
            }
        })
    } catch (e) {
        console.log(e);
    }
    // to prevent default form submit event
    return false;
}

```









