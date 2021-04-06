1. Include the `services.AddSingleton<IConfiguration>(Configuration);` in your Startup.cs
```c#
   public void ConfigureServices(IServiceCollection services)
   {
      services.AddControllersWithViews();
      services.AddRazorPages(); 

      services.AddSingleton<IConfiguration>(Configuration); //to get data from appsettings.json
   }
```
2. Inject it into your Controller
```c#
   public class ProjectController : Controller
   {
      public IConfiguration _iconfiguration;
      public ProjectController(IConfiguration configuration)
      {
         _iconfiguration = configuration;
      }

      public IActionResult Delete(bool confirm, int Id)
      {
          /////// code block ////////
          Database db = new Database(sql, _iconfiguration);

            return View();
        }
   }
```
3. And use it in other class
```c#
   public class Server
   {
      public NpgsqlConnection conn;
      public Server(IConfiguration _iconfiguration)
      {
         string connstring = String.Format(
                _iconfiguration
                .GetSection("ConnectionStrings")
                .GetSection("AuthDbContextConnection").Value
         );

          /// other code block /////
      } 
```









