- Create Search Service in API
```c#
public List<ToolingsVM> GetToolingBySearch(string description)
{
   ToolingsVM list = new ToolingsVM();

   string sql = "SELECT \"ToolingId\",description,source,qty,unit,price,od,od_max,type FROM \"Toolings\" ";
   sql += " WHERE description LIKE '%" + description + "%' ";
   sql += " ORDER BY description ";

   Database db = new Database(sql, _server);
   if (db.data.HasRows)
   {
     while (db.data.Read())
     {
        list.ListModel.Add(new ToolingsVM
        {
          ToolingId = Int32.Parse(db.data[0].ToString()),
                        description = db.data[1].ToString(),
                        source = db.data[2].ToString(),
                        qty = double.Parse(db.data[3].ToString()),
                        unit = db.data[4].ToString(),
                        price = double.Parse(db.data[5].ToString()),
                        od = double.Parse(db.data[6].ToString()),
                        od_max = double.Parse(db.data[7].ToString()),
                        type = db.data[8].ToString()
         });
      }
    }
    db.Close();
    List<ToolingsVM> model = list.ListModel.ToList();
    return model;
}
```
- Create Search Controller in API
```c#
[HttpGet("get-tooling-by-search/{description}")]
public IActionResult GetToolingBySearch(string description)
{
   var data = _toolingService.GetToolingBySearch(description);
    return Ok(data);
}
```
- Create search object in View
```cshtml
<input type="text" class="directInput" style="width:200px" name="description" id="description" value="@ViewBag.description" />
<a class="btn btn-outline-dark mx-0" id="description_search" 
   onclick="searchTooling('@Url.Action("Index", "Tooling", new{},Context.Request.Scheme)')" 
   value="search">
   <svg xmlns="http://www.w3.org/2000/svg" style="margin-left:-3px;margin-top:-3px"
      width="13" height="13" fill="currentColor" class="bi bi-search" viewBox="0 0 16 16">
      <path d="M11.742 10.344a6.5 6.5 0 1 0-1.397 1.398h-.001c.03.04.062.078.098.115l3.85 3.85a1 1 0 0 0 1.415-1.414l-3.85-3.85a1.007 1.007 0 0 0-.115-.1zM12 6.5a5.5 5.5 0 1 1-11 0 5.5 5.5 0 0 1 11 0z" />
   </svg>
</a>
```
- Create search function in js
```js
function searchTooling(url) {
    jQuery.ajax({
        type: "GET",
        url: url,
        data: jQuery.param({ search: document.getElementById("description").value }),
        success: function (res) {
            jQuery("#form-modal .modal-body").html(res);
            jQuery("#form-modal .modal-title").html("Tooling");
            jQuery("#form-modal").modal('show');
        }
    })
}
```
- Create Controller to call the API
```c#
public async Task<IActionResult> Index(string search)
{
            ViewBag.description = search;
            ViewBag.source = "-";
            ViewBag.qty = 1;
            ViewBag.unit = "-";
            ViewBag.price = 0;
            ViewBag.ToolingId = 0;
            ViewBag.od = 0;
            ViewBag.od_max = 0;
            ViewBag.type = "-";

            Tooling list = new Tooling();
            List<Tooling> tooling_ = new List<Tooling>();

            HttpClient clientdata = _api.Initial();

            ViewBag.PageCount = 1;
            ViewBag.CurrentPageIndex = 1;

            ViewBag.first = 1;
            ViewBag.last = 10;

            var action = "api/tooling/get-tooling-by-page/" + 1;
            if(search!="" && search != "-")
            {
                action = "api/tooling/get-tooling-by-search/" + search;
            }
            HttpResponseMessage resdata = await clientdata.GetAsync(action).ConfigureAwait(false);

            resdata.EnsureSuccessStatusCode();

            if (resdata.IsSuccessStatusCode)
            {
                var resultdata = resdata.Content.ReadAsStringAsync().Result;
                tooling_ = JsonConvert.DeserializeObject<List<Tooling>>(resultdata);

                ViewBag.PageCount = tooling_[0].PageCount;
                ViewBag.CurrentPageIndex = tooling_[0].CurrentPageIndex;

                foreach (var o in tooling_)
                {
                    list.data.Add(new Tooling
                    {
                        description = o.description,
                        source = o.source,
                        qty = o.qty,
                        unit = o.unit,
                        price = o.price,
                        od = o.od,
                        od_max = o.od_max,
                        type = o.type,
                        ToolingId = o.ToolingId

                    });
                }

            }
            List<Tooling> model = list.data.ToList();
            ViewData["data"] = model;

            return View();
        }
```
- Remember to set the initial call to the Index with parameter `search` set to `-` at js
```js
function showPopupMasterTooling(url, title) {
    jQuery.ajax({
        type: "GET",
        url: url,
        data: jQuery.param({ search: "-" }),
        success: function (res) {
            jQuery("#form-modal .modal-body").html(res);
            jQuery("#form-modal .modal-title").html(title);
            jQuery("#form-modal").modal('show');
        }
    })
}
```



