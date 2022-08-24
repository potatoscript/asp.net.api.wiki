### Home

|||
|---|---|
| ■ [Basic](#Basic)||
| ■ [1. Install packages](#Install-packages)||
| ■ [2. Adding a Entity Model Class](#Adding-a-Entity-Model-Class)||
| ■ [3. Adding Your EF Core DB Context](#Adding-Your-EF-Core-DB-Context)||
| ■ [4. Configure the appsettings.json](#Configure-appsettings.json)||
| ■ [10. HttpClient GetAsync()](#HttpClient-GetAsync)|Read data from database|
| ■ [11. HttpClient PostAsync()](#HttpClient-PostAsync)|Insert data into database|
| ■ [12. Select Distinct OrderBy](#Select-Distinct-OrderBy)|_context|
| ■ [13. Entity Framework Join Tables](#Join-Tables)|_context|

[home](#Home)
### Install-packages
- Install packages `Microsoft.EntityFrameworkCore.Tools(5.0.9)` and `Npgsql.EntityFrameworkCorePostgreSQL`

[home](#Home)
### Adding-a-Entity-Model-Class
- Create a folder called `Model` and a model class
- Entity Framework uses EDM (Entity Data Model) for all database-related operatioons
```c#
public class Food
    {
        public int FoodId { get; set; }

        [Column(TypeName = "character varying(5)")]
        public string name { get; set; }

        [Column(TypeName = "double precision")]
        public double price { get; set; }
    }
```

[home](#Home)
### Adding-Your-EF-Core-DB-Context
- let the model communicate with the database table
- The most important EF class. It is a bridge between your Entity classes model and the database tables
```c#
    public class FoodDbContext : DbContext
    {

        //public IConfiguration _configuration;

        //public CostDbContext(IConfiguration configuration)
        //{
        //    _configuration = configuration;
        //}

        //Constructor name the DbContextOptions as options and pass to the base class which is the dbcontext class
        public FoodDbContext(DbContextOptions<CostDbContext> options):base(options)
        {

        }

        //defined the table name of your model with DbSet
        // the get and set will enable the table name Costs to get and send data  to the database
        public DbSet<Cost> Costs { get; set; }

        //protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        //{
        //    base.OnConfiguring(optionsBuilder);
        //    string connstring = String.Format(
        //        _configuration
        //        .GetSection("ConnectionStrings")
        //        .GetSection("DbContextConnection").Value);

        //    optionsBuilder.UseNpgsql(connstring);

        //}

    }
```

[home](#Home)
### Configure-appsettings.json
4. configure the appsettings.json file to add the database connection string in our<br> 
Entity Db Context file
```json
"ConnectionStrings": {
    "DbContextConnection": "Server=localhost;Port=5432;Database=potato;UserId=potato;Password=potato"
  }
```

[home](#Home)
5. Go to the Startup.cs and assign the property of ConnectionString and add a services to use it
```c#
public class Startup
{
   public string ConnectionString { get; set; } //type prop and tab tab to auto generated the property for editing
   public Startup(IConfiguration configuration)
   {
       Configuration = configuration;
       ConnectionString = Configuration.GetConnectionString("DbContextConnection");
   } 

   public void ConfigureServices(IServiceCollection services)
   {
            services.AddControllers();
            
            //Configure DBContext with NpgSQL database
            services.AddDbContext<FoodDbContext>(options => options.UseNpgsql(ConnectionString));
            
            services.AddTransient<FoodService>();
   }

}
```

[home](#Home)
6. Adding Migration
- EF Core Migrations provides a way to incrementally update the database schema to keep in sync with the<br>
  application's data model while preserving existing data in the database.
```
PM> Add-Migration NameOftheMigration
```
- to let us to push the change to the database 
```
PM> Update-Database
```

[home](#Home)
7. Adding Web API Controller
```c#
[ApiController]
    [Route("api/[controller]")]
    public class DataController : ControllerBase
    {
        public FoodService _foodService;

        public DataController(FoodService foodService)
        {
            _foodService = foodService;
        }

        [HttpGet("get-all-foods")]
        public IActionResult GetAllCosts()
        {
            var allFoods = _foodService.GetAllFood();

            return Ok(allFoods);
        }

        [HttpGet("get-food-by-id/{id}")]
        public IActionResult GetCostById(int id)
        {
            var cost = _costService.GetCostById(id);

            return Ok(cost);
        }

        [HttpPost("add-cost")]
        public IActionResult AddCost([FromBody]CostVM cost)
        {
            _costService.AddCost(cost);

            return Ok();
        }

        [HttpPost("update-cost-by-id/{id}")]
        public IActionResult UpdateCostById(int id, CostVM cost)
        {
            var updateCost = _costService.UpdateCostById(id, cost);
            return Ok(updateCost);
        }

        [HttpPost("delete-cost-by-id/{id}")]
        public IActionResult DeleteCostById(int id)
        {
            _costService.DeleteCostById(id);

            return Ok();
        }


    }
```

[home](#Home)
8. Adding ModelView because we don't want to pass the id to the service<br>
- create a new folder named `ViewModel`
- copy paste the Food Model into the FoodVM class without the Id property.
```c#
public class FoodVM
{
        public string name { get; set; }

        public string price { get; set; }
}
```

[home](#Home)
9. Adding a services
```c#
public class FoodService
{
        private FoodDbContext _context;
        public FoodService(FoodDbContext context)
        {
            _context = context;
        }

        public void AddFood(FoodVM cost)
        {
            var _food = new Food()
            {
                name = food.plant,
                price = food.price,
            };
            _context.Foods.Add(_food);
            _context.SaveChanges();
        }

        public List<Cost> GetAllFood() => _context.Foods.ToList();

        public Cost GetFoodById(int foodId) => _context.Foods.FirstOrDefault(n => n.FoodId == foodId);

        public Cost UpdateFoodById(int foodId, FoodVM cost)
        {
            var _food = _context.Foods.FirstOrDefault(n => n.FoodId == foodId);
            //if we found the cost data then we will update the data
            if (_food != null)
            {
                _food.name = food.name;
                _food.price = food.price;
                _context.SaveChanges();
            }
            return _food;
        }

        public void DeleteFoodById(int foodId)
        {
            var _food = _context.Foods.FirstOrDefault(n => n.FoodId == foodId);
            //if we found the food data then we will update the data
            if (_food != null)
            {
                _context.Foods.Remove(_food);
                _context.SaveChanges();
            }

        }
}
```

[home](#Home)
### HttpClient-GetAsync
-Create CostAPI.cs Helper
```c#
using System.Net.Http;
namespace CostNag.Helper
{
    public class CostAPI
    {
        public HttpClient Initial()
        {
            var Client = new HttpClient();
            Client.BaseAddress = new Uri("http://localhost:58810");
            return Client;
        }
    }
}
```
-Create a Model
```c#
    public class Cost
    {
        public int CostId { get; set; }

        [Column(TypeName = "character varying(5)")]
        public string plant { get; set; }

        [Column(TypeName = "character varying(20)")]
        public string item_spec { get; set; }
```
-Create a Controller and use HttpClient 
```c#
CostAPI _api = new CostAPI();
public async Task<IActionResult> Index()
{
   List<Cost> cost = new List<Cost>();
   HttpClient client = _api.Initial();
   //the await operator suspends evaluation of the enclosing async method 
   //until the asynchronous operation represented by its operand completes
   HttpResponseMessage res = await client.GetAsync("api/data/get-all-costs");
   if (res.IsSuccessStatusCode)
   {
     var result = res.Content.ReadAsStringAsync().Result;
     cost = JsonConvert.DeserializeObject<List<Cost>>(result);
   }
   return View(cost);
}         
```
-Create View
```cshtml
@model IEnumerable<CostNag.Models.Cost>
<table>
    @foreach (var o in Model)
    {
        <tr>
            <td>@o.item_spec</td>
        </tr>
    }
</table>
```
-Read Data
```c#
public async Task<IActionResult> Read(int id)
{
            ViewBag.CostId = id;

            ListModel list = new ListModel();
            ViewData["plant"] = list.plant;
            ViewData["item_spec"] = list.item_spec;
            List<Cost> cost = new List<Cost>();
            HttpClient client = _api.Initial();
            HttpResponseMessage res = await client.GetAsync("api/data/get-all-costs");
            if (res.IsSuccessStatusCode)
            {
                var result = res.Content.ReadAsStringAsync().Result;
                cost = JsonConvert.DeserializeObject<List<Cost>>(result);
                foreach (var o in cost)
                {
                    list.partscode.Add(new ListModel
                    {
                        code = o.parts_code,
                        id = o.CostId.ToString()
                    });
                }
            }
            List<ListModel> model = list.partscode.ToList();
            ViewData["partscode"] = model;

            Cost costdata = new Cost();
            HttpClient clientdata = _api.Initial();
            var action = "api/data/get-cost-by-id/"+id;
            HttpResponseMessage resdata = await clientdata.GetAsync(action).ConfigureAwait(false);
            resdata.EnsureSuccessStatusCode();
            if (resdata.IsSuccessStatusCode)
            {
                var resultdata = resdata.Content.ReadAsStringAsync().Result;
                costdata = JsonConvert.DeserializeObject<Cost>(resultdata);
                ViewBag.customer = costdata.customer;
                ViewBag.parts_code = costdata.parts_code;
            }
            dynamic mymodel = new ExpandoObject();
            return View("Index",mymodel); 
}
```

[home](#Home)
### HttpClient-PostAsync
-Create Save Action in the Controller
```c#
using Newtonsoft.Json; //you need to install the NewTonsoft.Json package
public async Task<ActionResult<Cost>> Save(Cost model) //the model were the name item within the <form> in the view 
{
            HttpClient client = _api.Initial();

            var content = new StringContent(JsonConvert.SerializeObject(model),Encoding.UTF8, "application/json");

            HttpResponseMessage res = await client.PostAsync("api/data/add-cost", content).ConfigureAwait(false);
            res.EnsureSuccessStatusCode();
            if (res.IsSuccessStatusCode)
            {

                var result = res.Content.ReadAsStringAsync().Result;

                return Json(new
                {
                    isValid = true
                });

            }
            return Json(new
            {
                isValid = false
            });
}
```
-Create the View 
```cshtml
@model IEnumerable<CostNag.Models.Cost>

<form method="post" asp-action="Save" onsubmit="return jQueryAjaxPost(this);">
    <input type="submit" class="btn btn-info w-180" value="Save" />
    <input type="text" class="directInput" name="plant" id="plant" value="@ViewBag.plant" />
    <input type="text" class="directInput" name="item_spec" id="item_spec" value="@ViewBag.plant" />
    <input type="text" class="directInput" name="issue_date" id="issue_date" value="@ViewBag.plant" />
</form>
```

### Select-Distinct-OrderBy
[home](#Home)
```c#
public List<string> GetProcessNameByOD(double od)
{
   var _data = _context.ProcessesMaster
                .Where(n => n.od_min <= od && n.od_max >= od)
                .Select(d => d.process_name)
                .Distinct()
                .OrderBy(d => d)
                .ToList();

   return _data;

}
```
- Multiple in orderby
```c#
   var _data = _context.ProcessesMaster
                .OrderBy(d => d.process_type)
                .ThenBy(d2 => d2.process_name)
                .ToList();
```
```c#
public List<ProcessMasterVM> GetProcessNameByOD(double od)
{
            var _data = _context.ProcessesMaster
                .Where(n => n.od_min <= od && n.od_max >= od)
                .Select(d => new { d.process_name, d.process_type })
                .Distinct()
                .OrderBy(d => d.process_name)
                .ToList();

            List<ProcessMasterVM> list = new List<ProcessMasterVM>();
            foreach (var i in _data)
            {
                list.Add(new ProcessMasterVM { 
                    process_name = i.process_name,
                    process_type = i.process_type
                });
            }
            return list;
}
```

### Join Tables
[home](#Home)
```c#
var entryPoint = dbContext.tbl_EntryPoint
   .Join(dbContext.tbl_Entry, 
           c=> c.EID, 
           cm=> cm.EID, 
          (c, cm) => new { 
               UID = cm.OwnerUID, 
               TID = cm.TID, 
               EID = c.EID, 
       }).Where(a => a.UID == user.UID).Take(10);
```
```c#
var entryPoint = (
    from ep in dbContext.tbl_EntryPoint 
    join e in dbContext.tbl_Entry on ep.EID equals eEID
    join t in dbContext.tbl_Title on e.TID equals t.TID
    where e.OwnerID == user.UID
    select new {
       UID = e.OwnerID,
       TID = e.TID,
       Title = t.Title,
       EID = e.EID
    }).Take(10)
```





