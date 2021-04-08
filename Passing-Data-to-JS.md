1. Get the URL of the ACTION
   - you can do it via using `@Url.Action("Read","Project")` to get the data from the controller as below
   ```cshtml
    <script>
       //to get the project database data and pass to javascript 
       // to genearte the project table via ajax call
       function DataUrl() {
          return '@Url.Action("Read","Project")'
       }
   </script>
   ```
  - and return the value to javascript or you can direct wirte `'/PROJECT/READ'` at the url 
   ```javascript
      /***if your app upload outside Default Web site***/
      var _url = "/";
      /***if your app upload under Default Web site***/
      //var _url = "/myProjectFolder/";

      jQuery.ajax({
        type: 'GET',
        url: url+"PROJECT/READ",  /// or DataUrl(),
        success: function (result) {
            for (var j = 0; j < result.length; j++) {
                t += "<tr>";
                t += "<td>" + (j+1) + "</td>";
                t += "<td>" + result[j]["name"] + "</td>";
                t += "<td>" + result[j]["pic"] + "</td>";
                t += "<td>" + result[j]["duedate"] + "</td>";
                t += "<td>" + result[j]["detail"] + "</td>";
                t += "<td style='display:none'>" + result[j]["id"] + "</td>";
                t += "<td></td>";
                for (var k = 0; k < n; k++) {
                    t += "<td></td>";
                }
                t += "</tr>";
            }
        }
     });
   ```