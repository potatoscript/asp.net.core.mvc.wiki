### home
|||
|---|---|
| ■ [TempData](#TempData)||
| ■ [ViewBag](#ViewBag)||
| ■ [ViewData](#ViewData)||


[home](#home)
### TempData
1. Set the `TempData[]` in the Controller
```c#
   public IActionResult Edit(int? Id)
        {
            try
            {
                Database d = new Database();
                string sql = "SELECT " + 
                                d.project_name + ", " +
                                d.pic + ", " +
                                d.due_date + ", " +
                                d.project_detail + " " +
                                " FROM " + d.table +
                                " WHERE " + d.id + "= '" + Id + "' ";
                Database db = new Database(sql);
                db.Open();
                if (db.data.HasRows)
                {
                    while (db.data.Read())
                    {
                        TempData["name"] = db.data[0].ToString().Trim();
                        TempData["pic"] = db.data[1].ToString().Trim();
                        TempData["duedate"] = db.data[2].ToString().Trim();
                        TempData["detail"] = db.data[3].ToString().Trim();
                    }
                }
                        db.Close();
            }
            catch (Exception e)
            {
                TempData["alert"] = e.Message;
            }
            return View();
        }
```
   - the following `Edit(int id, Project model)` is for posting the data to database on submit  
   - note all your attributes will go before the `Project model`
```c#
        [HttpPost]
        [ValidateAntiForgeryToken]
        public IActionResult Edit(int? Id, Project model)
        {
            if (Id == null || Id == 0)  //this is used for the validation as well but in the server side
            {
                return NotFound();
            }
            else 
            {
                try
                {
                    Database d = new Database();
                    string sql = "UPDATE " + d.table + " SET( " +
                                    d.project_name + ", " +
                                    d.pic + ", " +
                                    d.due_date + ", " +
                                    d.project_detail + " " +
                                    ")=(" + 
                                    "'" + model.name + "'," +
                                    "'" + model.pic + "', " +
                                    "'" + model.duedate + "', " +
                                    "'" + model.detail + "') " +
                                    " WHERE "+d.id+"= '"+Id+"' ";
                    Database db = new Database(sql);
                    db.Open();
                    db.Close();
                   // TempData["alert"] = "Updated";
                    return RedirectToAction("List");
                }
                catch (Exception e)
                {
                    TempData["alert"] = e.Message;
                }
            }
            return View();
        }
```
2. Create a Button to trigger the Controller
   - use &nbsp for spacing
   - `asp-route-Id` attribute of Id 
   - you can set other attribute like `asp-route-class` and so on with `asp-route-[your attribute name]`
```cshtml
   <a asp-controller="Project" asp-action="Edit" asp-route-Id="@item.Id" class="btn btn-primary mx-2">
      <i class="fas fa-edit"></i> &nbsp; Edit
   </a>
```
3. You can get the database data to the target View as below with `TempData[]`
   For example : `<input asp-for="name" value="@TempData["name"]" class="form-control" />`
```cshtml
    <div class="form-group row">
       <div class="col-4">
          <label asp-for="name"></label>
       </div>
       <div class="col-8">
          <input asp-for="name" value="@TempData["name"]" class="form-control" />
             <span asp-validation-for="name" class="text-danger"></span>
        </div>
     </div>
                
```


[home](#home)
### ViewBag
- js
```js
window.location.href = "Project/Detail?id="+table.rows[ri].cells[5].innerText;
```
- Controller
```c#
public IActionResult Detail(int? id)
{
   ViewBag.id = id;
   return View();
}
```
- View
```cshtml
<input id="td_tms_id" value="@ViewBag.id" />
```


[home](#home)
### ViewData
- Dictionary of weakly typedd objects
- Use string keys to store and retrieve data
```c#
public ViewReult Details()
{
   Employee model = _employeeRepository.GetEmployee(1);
   ViewData["Employee"] = model;
   ViewData["PageTitle"] = "Employee Details";
   return View();
}
```
- Details.cshtml
```cshtml
<h3>@ViewData["PageTitle"]</h3>
@{
    var employee = ViewData["Employee"] as EmployeeManagement.Models.Employee; // we need to cast the type of the data if it is not string
}
<div>
 Name : @employee.Email
</div>
```
















