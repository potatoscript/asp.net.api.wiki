- View
```javascript
const queries = '&itemLst=' + this.zipFileList; // this.zipFileList = [1,2,3,4,5]
this.$axios
  .get(encodeURI('/api/main/maintenancesetting/downloadzip?'+queries))
  .then((response) => {
     if(response.data != null){
       console.log(response.data) 
     }
   }
   .catch((error) => {
      console.log(error)   
    })
   .finally(()=>{
    })
```
- Controller
```c#
private readonly ILogger<MaintenanceSettingController> logger;
private EquipmentCSVLinkRepository equipmentCSVLinkRepository;
public MaintenanceSettingController(ILogger<MaintenanceSettingController> logger)
{
  this.logger = logger;
  this.equipmentCSVLinkRepository = new EquipmentCSVLinkRepository(logger);
}

[HttpGet]
[Route("downloadzip")]
public async Task<ActionResult<string>> ViewData(string itemList)
{
   this.equipmentCSVLinkRepository.DownloadZip(itemList);
   return null;
}
```


