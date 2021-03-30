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
3. Create the `showInPoup()` function in your javascript file `site.js`
```js
function showInPopup(url, title) {

    var $j = jQuery.noConflict();
    
    $j.get(url, function (res) {
        $j("#form-modal .modal-body").html(res);
        $j("#form-modal .modal-title").html(title);
        $j("#form-modal").modal('show');
    });

}
```
4. To hide the master layout in the popup window: type `Layout=null` in the View
```cshtml
@{
    ViewData["Title"] = "Create";
    Layout = null;

}

```










