- Create Json Data 
```json
[
 {
  "docTypeName" : "A",
  "downloadCsvList":[
     {
       "id": 81,
       "name": "LIM",
        "age": 45
     },
     {
       "id": 81,
       "name": "LIM",
        "age": 45
     }
    ]
  },
  {
  "docTypeName" : "A",
  "downloadCsvList":[
     {
       "id": 81,
       "name": "LIM",
        "age": 45
     },
     {
       "id": 81,
       "name": "LIM",
        "age": 45
     }
    ]
  }
 }
]
```
- c#
```c#
public Dictionary<string, List<EquipmentCSVLinkEntity>> GetCSVLinkList(int equipmentID)
{
  IEnumerable<EquipmentCSVLinkEntity> list = this.equipmentCSVLinkRepository.GetCSVLinkEntity(equipmentID);
  
  Dictionary<string, List<EquipmentCSVLinkEntity>> settingItemList = new Dictionary<string, List<EquipmentCSVLinkEntity>>();

  Dictionary<string, List<EquipmentCSVLinkEntity>> itemList = new Dictionary<string, List<EquipmentCSVLinkEntity>>();

  foreach (var item in list)
 {
   item.CsvPathName = item.EquipmentDataOccurrenceDate + '_' + item.EquipmentName + '_' + item.DocTypeName + ".zip";

   if (settingItemList.ContainsKey(item.DocTypeName))
   {
     settingItemList[item.DocTypeName].Add(item);
   }
   else
   {
     List<EquipmentCSVLinkEntity> settingItemData = new List<EquipmentCSVLinkEntity>();
     settingItemData.Add(item);
     settingItemList[item.DocTypeName] = settingItemData;
   }


    /* before using the hash table technique
    // Zipﾌｧｲﾙ一覧をDictionaryに展開する（ﾌｧｲﾙ種類の識別のため 装置データ:1, 装置履歴:2, その他:3）
    if (item.DocTypeId == "1")
    {
                    settingItemData.Add(item);
                }

                if (item.DocTypeId == "2")
                {
                    settingItemHistory.Add(item);
                }

                if (item.DocTypeId == "3")
                {
                    settingItemOther.Add(item);
                }
                */
            }

            /*
            settingItemList.Add("1", settingItemData);
            settingItemList.Add("2", settingItemHistory);
            settingItemList.Add("3", settingItemOther);
            */

            return settingItemList;
        }

```
- front end vuejs
```vue.js
this.$axios
        .get(process.env.API.EQUIPMENT_OTHER_DATA, config)
        .then((response) => {
          console.log(response.data)
          if (response.data != null) {
            // ﾌｧｲﾙ種類の識別 装置データ:1, 装置履歴:2, その他:3
            self.settingItemDataList = response.data
            // self.settingItemHistoryList = response.data[2]
            // self.settingItemOtherList = response.data[3]
          }
        })




fetchEquipementDataFile() {
      const queries = {
        equipmentId: this.routeQuery.equipmentId
      }
      const config = {
        headers: { 'Content-Type': 'application/json', 'Cache-Control': 'no-cache' },
        params: queries
      }
      this.settingItemDataList = []
      const self = this
      this.isLoading = true
      this.$axios
        .get(process.env.API.EQUIPMENT_OTHER_DATA, config)
        .then((response) => {
          if (response.data != null) {
            self.settingItemDataList = response.data
          }
        })
        .catch((error) => {
          console.log('プルダウンの一覧を取得エラー' + error)
        })
        .finally(() => {
          this.isLoading = false
        })
    },




<v-expansion-panels
      v-for="(modelList, i) in settingItemDataList"
      :key="i"
      :class="{ hiddenDrawerAll: false }"
      mandatory
      justify="end"
      class="mt-2"
    >
      <v-expansion-panel readonly>
        <v-expansion-panel-content class="pb-3">
          <v-row no-gutters>
            {{ i }}
            {{ $t('Common.pastCSVOutput') }}
          </v-row>
          <v-row justify="space-between" align="center" class="pr-4">
            <!--▼ 装置別ZIP一覧 ***********************************************▼-->
            <v-col cols="12" md="4">
              <all-multi-select
                v-model="modelList[i]"
                :settingItemMasterList="settingItemDataList[i]"
                :placeholder="$t('Common.zipFileList')"
                :limit="multiSelectLimit"
                tag-value="csvLinkId"
                tag-name="csvPathName"
              />
            </v-col>
            <!--▲ 装置別ZIP一覧 ***********************************************▲-->
            <!--▼ CSV出力 ************************************************▼-->
            <v-btn
              @click="downloadZipFile(settingItemDataList[i], modelList[i], i)"
              color="primary"
            >
              {{ $t('Common.csvWriterButton') }}
            </v-btn>
            <!--▲ CSV出力 ************************************************▲-->
          </v-row>
        </v-expansion-panel-content>
      </v-expansion-panel>
    </v-expansion-panels>







downloadZipFile(settingItemDataList, modelIdList, type) {
      this.isLoading = true
      if (modelIdList === undefined) {
        this.$refs.messageDialogComponent.showMessageDialog('Common', 'noZipFileSelect')
        return false
      }
      // 年月を設定する
      settingItemDataList.forEach((element) => {
        this.fileYearMonth.push(element.equipmentDataOccurrenceDate + '_' + element.csvLinkId)
      })
      const queries =
        '&fileId=' +
        modelIdList +
        '&fileName=' +
        this.routeQuery.equipmentName +
        '_' +
        type +
        '&yearMonth=' +
        this.fileYearMonth

      this.$axios
        .get(process.env.API.EQUIPMENT_OTHER_DOWNLOADZIP + '?' + queries, {
          responseType: 'blob'
        })
        .then((response) => {
          if (response.data.size > 0) {
            const blob = new Blob([response.data], {
              type: 'application/zip'
            })
            const contentDisposition = response.headers['content-disposition']
            const filenameRegex = /filename\*[^;=\n]*=((['"]).*?\2|[^;\n]*)/
            let fileName = filenameRegex.exec(contentDisposition)[1].split("''")[1]
            fileName = decodeURI(fileName).replace(/\+/g, ' ')
            // ZIPﾌｧｲﾙをダウンロードする
            saveAs(blob, fileName)
          } else {
            this.$refs.messageDialogComponent.showMessageDialog('Common', 'noZipFileFound')
          }
        })
        .catch((error) => {
          console.log('ﾌｧｲﾙをダウンロードエラー' + error)
        })
        .finally(() => {
          this.isLoading = false
        })
    },


```



