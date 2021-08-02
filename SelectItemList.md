```cshtml
@model.DataModel
<select class="form-control" asp-for="thismonth"  asp-items="ViewBag.Months"></select>
```
```c#
public class DataModel
{
        public string Id { get; set; }
        public string Text { get; set; }
        public string thismonth { get; set;}
}
```
```c#
var model = new DataModel()
{
   thismonth = "02" 
};
ViewBag.Months = GetMonths().Select(x => new SelectListItem()
{
   Text = x.Text,
   Value = x.Id
}).ToList();
```
```c#
private List<DataModel> GetMonths()
{
   return new List<DataModel>()
   {
      new DataModel() { Id = "01", Text =  "January"},
      new DataModel() { Id = "02", Text =  "February"}
   };
}
```



