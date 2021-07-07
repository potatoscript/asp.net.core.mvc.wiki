1. create a caller in the VIEW
```cshtml
<a class="btn btn-outline-dark mx-1"
asp-controller="Upload"
asp-action="DownloadManual">?</a>
```
2. You need to specify the HttpGet with unit name
```c#
[HttpGet("downloadmanual")]
public IActionResult DownloadManual()
{
    String ReadPath = Path.Combine(myPath, "manual.pptx");
    var net = new System.Net.WebClient();
    var data = net.DownloadData(ReadPath);
    var content = new System.IO.MemoryStream(data);
    return File(content, "application/octet-stream", "manual.pptx");
}
```
```c#
[HttpGet("download")]
public IActionResult Download(String fileName)
{
    String ReadPath = Path.Combine(myPath, fileName);
    var net = new System.Net.WebClient();
    var data = net.DownloadData(ReadPath);
    var content = new System.IO.MemoryStream(data);
    return File(content, "application/octet-stream", fileName);
}
```