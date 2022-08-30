- FrontEnd vue js
```vue
const config = {
   headers:{ 'Content-Type': 'application/json', 'Cache-Control': 'no-cache' },
   params: this.routeQuery
} 
const self = this
this.$axios
.get(process.env.API.EQUIPMENT_OTHER_DATA, config)
.then((response) => {
  if (response.data != null) {
    response.data.forEach((element) => {
       self.settingItemDataList.push(element.csvPath) 
    })

   // if only one dimension array
    self.settingItemDataList = response.data
  }
})
```
- Controller
```c#
private readonly ILogger<MyController> logger;
private EquipmentCSVLinkService equipmentCSVLinkService;

public MyController(ILogger<MyController> logger)
{
  this.equipmentCSVLinkService = new EquipmentCSVLinkService(logger);
}

[HttpGet]
[Route("viewdata")]
public async Task<IEnumerable<EquipementCSVLinkEntity>> ViewData(int modelID)
{
  this.logger.LogInformation("<S> DataFile.Get");
  IEnumerable<EquipementCSVLinkEntity> settingItemList = this.equipmentCSVLinkService.GetCSVLinkEntity(modelID);
  this.logger.LogInformation("<E> DataFile.Get");
   return settingItemList;
}
```
- EquipmentCSVLinkService
```c#
using Dapper;  // you have to install SqlBuilder first
using SYstem.Data; // for IDbConnection

private readonly ILogger logger;
public EquipmentCSVLinkService(ILogger logger)
{
   this.logger = logger;
}
public  IEnumerable<EquipementCSVLinkEntity> GetSCVLinkEntity(int modelId)
{
   using (IDbConnection dbConnection = Connection)
   {
      dbConnectoin.Open();
      try
      {
          var builder = new SqlBuilder();
          builder.Select("CSV.csv_path");
          builder.Where("EQT.model_id = @model_id");
          builder.AddPaameters(new { @model_id = modelId });
          builder.LeftJoin("m_equipment EQT ON EQT.equipment_id = CSV.equipment_id ");
          var builderTemplate = builder.AddTemplate("Select /**select**/ from t_equipment_csv_link CSV /**leftjoin**/ /**where**/ ");
          return dbConnection.Query<EquipemnetCSVLinkEntity>(builderTemplate.RawSql, builderTemplate.Parameters);
      }
      catch(Exception ex)
      {
         this.logger.LogError(ex, ex.Message, null);
         throw ex;
      }
   }
}
```
- RepositoryBase
```c#
using System;
using System.Data;
using Npgsql;

public abstract class RepositoryBase
{
   protected readonly string connectionString;
   protected readonly string schemaName;
  
   protected RepositoryBase()
  {
     var connectionStrTemplate = Environment.GetEnvironmentVariable("POSTGRESQLCONNSTR_PostgreSQL");
     var dbHost = Environment.GetEnvironmentVariable("HOST_NAME");
     var dbName = Environment.GetEnvironmentVariable("DB_NAME");
     var dbUser = Environment.GetEnvironmentVariable("USER_NAME");
     var dbPassword = Environment.GetEnvironmentVariable("USER_PASSWORD");
     this.schemaName = Environment.GetEnvironmentVariable("SCHEMA_NAME");
     this. coonnetionString = string.Format(connectionStrTemplate, dbHost, dbName, dbUser, dbPassword);
  }

  protected IDbConnection Connection
  {
     get { return new NpgsqlConnection(this.connectionString);}
  }  

}
```
- Properties > launchSettings.json
```json
{
  "iisSetings" :{
  },
  "profiles" : {
     "IIS Express" : {
         "commandName": "Project",
         "launchBrowser" : false,
         "environmentVariables": {
            "ASPNETCORE_ENVIRONMENT": "local",
            "HOST_NAME": "xxxxx",
            "DB_NAME": "xxxxx",
            "SCHEMA_NAME": "xxxxx",
            "USER_NAME": "xxxx",
            "USER_PASSWORD": "xxxxx",
            "POSTGRESQLCONNSTR_PostgreSQL": "Server=[0].postgres.database.asuze.com;Database=[1];Port=5432;User Id=[2]@[0];Password=[3];Ssl Mode=Require; Maximum Pool Size=45;",    
          }
      } 
   }
}
```




