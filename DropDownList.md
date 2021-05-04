1. Create Model List : List<SelectListItem>
```c#
public List<SelectListItem> list= new List<SelectListItem>
{
   new SelectListItem{Value = "#aae2e9",Text = "Blue"},
   new SelectListItem{Value = "#e3ae5b",Text = "Coco"},
   new SelectListItem{Value = "#d7d7d7",Text = "Grey"},
   new SelectListItem{Value = "#ccffcc",Text = "Green"},
   new SelectListItem{Value = "#ffd800",Text = "Orange"}, 
   new SelectListItem{Value = "#f6cffb",Text = "Pink"},
   new SelectListItem{Value = "#d7abff",Text = "Purple"},
   new SelectListItem{Value = "#ff9999",Text = "Red"},
   new SelectListItem{Value = "#ffffff",Text = "White"},
   new SelectListItem{Value = "#fff2a9",Text = "Yellow"}
};
```
2. Controller: inject into ViewData
```c#
Master model = new Master();
ViewData["Color"] = model.list;
```
3. View: Display the list in the <select>
```cshtml
<select 
   onchange="this.style.background=this.options[this.selectedIndex].value;"  
   asp-for="colour" 
   style="background-color:@TempData["colour"]" 
   class="form-control">
      <option>Pick Colour</option>
       @{
           foreach (var i in (List<SelectListItem>)ViewData["Color"])
           {
             if (TempData["colour"].ToString().Trim() == i.Value.ToString().Trim())
             {
               <option selected style="background-color:@i.Value" value="@i.Value">@i.Text</option>
             }
             else
             {
               <option style="background-color:@i.Value" value="@i.Value">@i.Text</option>
             }
           }
       }
</select>
```







