### Home

|||
|---|---|
| ■ [ZipArchive.CreateEntry](#ZipArchive-CreateEntry)|Add new files to an exsting zip archive|
| ■ [ZipArchive.Entries](#ZipArchive-Entries)|Retrieve all the files from a zip archive|


### ZipArchive CreateEntry
[home](#Home)

1. httpRequest at the frontend 
```vue.js
const queries = '&fileValue=' + myList + '&fileName=' + this.routeQuery.equipmentName + '_' + fType
this.$axios
     .get(process.env.API.EQUIPMENT_OTHER_DOWNLOADZIP + '?' + queries)
     .then((response) => {
        document.location.href = response.request.reponseURL
     })  
```
2. backend
```c#
[HttpGet]
[Route("downloadzip")]
public async Task<ActionResult> GetZipFile(string fileName, string fileName)
{
   byte[] result = this.equipmentCSVLinkService.GetZipFile(fileValue);
   return this.File(result, "application/zip", fileName + ".zip");
}
```
3. Download the file from Azure Blob into memory stream and zip them up
```c#
static string connectionString = Environment.GetEnvironmentVariable("BACKUP_BLOB_ACCOUNT_KEY");
static string containerName = Environment.GetEnvironmentVariable("BACKUP_BLOB_ACCOUNT_CONTAINER_NAME");
public byte[] GetZipFile(string fileValue)
{
  BlobServiceClient blobServiceClient = new BlobServiceClient(connectionString);
  BlobContainerClient containerClient = blobServiceClient.GetBlobContainerClient(containerName);
  var blobs = containerClient.GetBlobs();
  using (MemoryStream ms = new MemoryStream())
  {
    using (ZipArchive archive = new ZipArchive(ms, ZipArchiveMode.Create))
    { 
       foreach (var blob in blobs)
       {
          string[] file = blob.Name.Split('/');
          string[] _fileValue = fileValue.Split(',').ToArray();
          foreach (dynamic f in _fileValue)
          {
             if (f == blob.Name)
             {
                MemoryStream ms2 = new MemoryStream();
                BlobClient blobClient = containerClient.GetBlobClient(blob.Name);
                blobClient.DownloadTo(ms2);
                byte[] content = ms2.ToArray();
                ZipArchiveEntry orderEntry = archive.CreateEntry(file[2]);
                using (BinaryWriter writer  = new BinaryWriter(orderEntry.Open()))
                { 
                   // write the binary data
                   writer.Write(content);
                }
             }  
          }
       }
    }
    return ms.ToArray();
  }
}
```

### ZipArchive Entries
[home](#Home)
- the following will output the unzipped files into the memorystream
```c#
BlobServiceClient blobServiceClient = new BlobServiceClient(connectionString);
BlobContainerClient containerClient = blobServiceClient.GetBlobContainerClient(containerName);
var blobs = containerClient.GetBlobs();

using (MemoryStream ms = new MemoryStream())
{
 MemoryStream ms2 = null;
 using (ZipArchive archive = new ZipArchive(ms, ZipArchiveMode.Create))
 {
   foreach (var blob in blobs)
   {
     string[] file = blob.Name.Split('/');
     // コンマ文字列を文字列配列に変換する
     string[] _fileValue = fileValue.Split(',').ToArray();
     foreach (dynamic f in _fileValue)
     {
       if (f == blob.Name)
       {
        // blobﾌｧｲﾙ保存用メモリストリーム作成してﾌｧｲﾙをダウンロードする
        ms2 = new MemoryStream();
        BlobClient blobClient = containerClient.GetBlobClient(blob.Name);
        blobClient.DownloadTo(ms2);
        byte[] content = ms2.ToArray();

        //Stream data = new MemoryStream(); // The original data
        Stream unzippedEntryStream; // Unzipped data from a file in the archive

        ZipArchive archive2 = new ZipArchive(ms2);
        foreach (ZipArchiveEntry entry in archive2.Entries)
        {
          if (entry.FullName.EndsWith(".csv", StringComparison.OrdinalIgnoreCase))
          {
           unzippedEntryStream = entry.Open(); // .Open will return a stream
           /*
           ZipArchiveEntry orderEntry = archive.GetEntry(entry.Name);
           using (StreamWriter writer = new StreamWriter(orderEntry.Open()))
           {
             writer.BaseStream.Seek(0, SeekOrigin.End);
             writer.WriteLine("append line to file");
           }
           orderEntry.LastWriteTime = DateTimeOffset.UtcNow.LocalDateTime;
           */
         }
      }
      /*
      ZipArchiveEntry orderEntry = archive.CreateEntry(file[2]);
      using (BinaryWriter writer = new BinaryWriter(orderEntry.Open()))
      {
       // write the binary data
       writer.Write(content);
      }
      */
     }
    }
   }
  }
  return ms2.ToArray();
}
```











