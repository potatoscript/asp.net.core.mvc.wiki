### Home

|||
|---|---|
| ■ [ZipArchive.CreateEntry](#ZipArchive-CreateEntry)|Add new files to an exsting zip archive|
| ■ [ZipArchive.Entries](#ZipArchive-Entries)|Retrieve all the files from a zip archive|
| ■ [Working Example](#Working-Example)|Download Unzip Zip|
| ■ [lean version](#Lean-Version)|Break down the code into separate methods|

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
### Working Example
[home](#Home)
```c#
[HttpGet]
[Route("downloadzip")]
public async Task<ActionResult> GetZipFile(string fileId, string fileName, string fileType, string yearMonth)
{
 // Blobフォルダー検索パラメータ
            string path = "equipment/cs";
            if (fileType == "history") path = "equipment-history/cs";
            if (fileType == "other") path = "equipment-other/cs";

            byte[] result = await this.equipmentCSVLinkService.GetZipFile(fileId, path);

            // 1ﾃﾞｰﾀごとの出力時のZipﾌｧｲﾙ名称設定
            // 例：fileId = 99  and yearMonth= 202209_100,202208_99 then fDate[0] = 202208
            string[] fId = fileId.Split(',').ToArray();
            if(fId.Length == 1)
            {
                string[] fDate = yearMonth.Split(',').ToArray();
                foreach (string d in fDate)
                {
                    string[] fDateId = d.Split('_').ToArray();
                    if (fDateId[1].ToString() == fId[0].ToString())
                    {
                        fileName = fDateId[0].ToString() + "_" + fileName;
                    }
                }
            }
            // Zipﾌｧｲﾙをクライアントに返す
            return this.File(result, MediaTypeNames.Application.Zip, fileName + ".zip");           
}
```
```c#
namespace IotRmsWeb.Services.MaintenanceSetting
{
    /// <summary>
    /// その他タブ画面サービスクラス
    /// </summary>
    public class MaintenanceSettingService
    {
        private readonly ILogger<MaintenanceSettingController> logger;
        private EquipmentCSVLinkRepository equipmentCSVLinkRepository;

        string connectionString = Environment.GetEnvironmentVariable("IOTRMS_BACKUP_BLOB_ACCOUNT_KEY");
        string containerName = Environment.GetEnvironmentVariable("IOTRMS_BACKUP_BLOB_ACCOUNT_CONTAINER_NAME");

        /// <summary>
        /// コンストラクター
        /// </summary>
        /// <param name="logger">ロガー</param>
        public MaintenanceSettingService(ILogger<MaintenanceSettingController> logger)
        {
            this.logger = logger;
            equipmentCSVLinkRepository = new EquipmentCSVLinkRepository(logger);
        }

        /// <summary>
        ///  その他タブ画面の装置ZIPﾌｧｲﾙ一覧を取得する
        ///  　　装置ZIPﾌｧｲﾙ一覧のプルダウン
        /// </summary>
        /// <param name="equipmentID">装置ID</param>
        /// <returns>装置ZIPﾌｧｲﾙ一覧のプルダウンﾃﾞｰﾀ</returns>
        public IEnumerable<EquipmentCSVLinkEntity> GetCSVLinkEntity(int equipmentID)
        {
            return equipmentCSVLinkRepository.GetCSVLinkEntity(equipmentID);
        }

        /// <summary>
        /// Azure BLOB からメモリストリームにファイルを解凍してバイト形式で返す
        /// </summary>
        /// <param name="fileId">対象ZIPﾌｧｲﾙId</param>
        /// <param name="path">Blob対象フォルダー</param>
        /// <returns>バイト形式ファイル</returns>
        public async Task<byte[]> GetZipFile(string fileId, string path)
        {
            BlobServiceClient blobServiceClient = new BlobServiceClient(connectionString);
            BlobContainerClient containerClient = blobServiceClient.GetBlobContainerClient(containerName);

            MemoryStream ms = new MemoryStream();
            // ms記録内容を作成する
            using (ZipArchive archive = new ZipArchive(ms, ZipArchiveMode.Create))
            {
                // Blob からターゲット Path ファイルをフェッチする
                await foreach (BlobItem blob in containerClient.GetBlobsAsync(BlobTraits.None, BlobStates.None, path))
                {
                    // コンマ文字列を文字列配列に変換する
                    string[] csvId = fileId.Split(',').ToArray();
                    IEnumerable<EquipmentCSVLinkEntity> csvEntity = null;
                    // 選択したファイルをループする
                    foreach (string id in csvId)
                    {
                        // 対象csvPathを取得する
                        csvEntity = equipmentCSVLinkRepository.GetCSVpath(int.Parse(id));
                        foreach (var csv in csvEntity)
                        {
                            if (csv.CsvPath == blob.Name)
                            {
                                // blob記録作成
                                // blobﾌｧｲﾙ保存用メモリストリーム作成してﾌｧｲﾙをストリームにダウンロードする
                                ZipArchive archive_blobFile = BlobFileToMemoryStream(containerClient, blob.Name);

                                // 各ストリームのBlobﾌｧｲﾙを解凍する
                                foreach (ZipArchiveEntry entry in archive_blobFile.Entries)
                                {
                                    if (entry.FullName.EndsWith(".csv", StringComparison.OrdinalIgnoreCase))
                                    {
                                        // 解凍されたBlobﾌｧｲﾙストリームをメモリストリームに保存する
                                        MemoryStream ms_unzippedEntryStream = new MemoryStream();
                                        // 解凍されたBlobﾌｧｲﾙをストリームに仮保存
                                        Stream unzippedEntryStream = entry.Open();
                                        unzippedEntryStream.CopyTo(ms_unzippedEntryStream);

                                        // メモリストリームに保存された解凍ﾌｧｲﾙをバイト形式ファイルに作成する
                                        ZipArchiveEntry ms_Entry = archive.CreateEntry(entry.Name); // Byteﾌｧｲﾙ名を設定する
                                        // BlobﾌｧｲﾙコンテンツをByteﾌｧｲﾙに追加する
                                        using (BinaryWriter writer = new BinaryWriter(ms_Entry.Open()))
                                        {
                                            // write the binary data
                                            writer.Write(ms_unzippedEntryStream.ToArray(), 0, ms_unzippedEntryStream.ToArray().Length);
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            }
            return ms.ToArray();
        }

        /// <summary>
        /// Blobﾌｧｲﾙをストリームに展開
        /// </summary>
        /// <param name="containerClient">コンテナ</param>
        /// <param name="blobName">対象BlobﾌｧｲﾙPath</param>
        /// <returns>zip アーカイブ形式Blobﾌｧｲﾙ</returns>
        private ZipArchive BlobFileToMemoryStream(BlobContainerClient containerClient, string blobName)
        {
            MemoryStream ms_blobFile = new MemoryStream();
            BlobClient blobClient = containerClient.GetBlobClient(blobName);
            blobClient.DownloadTo(ms_blobFile);
            return new ZipArchive(ms_blobFile);
        }
    }
}
```
### Lean Version
[home](#Home)
1. 
```c#

```







