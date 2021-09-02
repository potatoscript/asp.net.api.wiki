### Home

|||
|---|---|
| ■ [Basic](#Basic)||
| ■ [1. Install packages](#Install-packages)||
| ■ [2. Adding a Entity Model Class](#Adding-a-Entity-Model-Class)||
| ■ [3. Adding Your EF Core DB Context](#Adding-Your-EF-Core-DB-Context)||
| ■ [4. Configure the appsettings.json](#Configure-appsettings.json)||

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

        [HttpPut("update-cost-by-id/{id}")]
        public IActionResult UpdateCostById(int id, [FromBody]CostVM cost)
        {
            var updateCost = _costService.UpdateCostById(id, cost);

            return Ok(updateCost);
        }

        [HttpDelete("delete-cost-by-id/{id}")]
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







