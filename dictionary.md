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






