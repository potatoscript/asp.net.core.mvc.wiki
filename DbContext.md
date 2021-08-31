### Home

|||
|---|---|
| ■ [Basic](#Basic)||
| ■ [Adding data via the DbContext](#Adding-data-via-the-DbContext)||
| ■ [Delete data via the DbContext](#Delete-data-via-the-DbContext)||
| ■ [Modifying data via the DbContext](#Modifying-data-via-the-DbContext)||
| ■ [EF Migration show Empty Up() Down() methods](#EF-migration-show-empty-Up-Down-methods)||

[home](#Home)
### Basic
DbContext is a combination of the Unit Of Work and Repository patterns such that it can be used to query<br>
from a database and group together changes that will then be written back to the store as a unit.<br>
DbContext is conceptually similiar to ObjectContext.<br>

DbContext is an important class in Entity Framework API. <br>
It is a bridge between your domain or entity classes and the database.<br>


1. Create a Model called Project inside the `Models` folder
```c#
namespace TaskManagement.Models
{
    public class Project
    {
        
        public int Id { get; set; }
        public string name { get; set; }
        public string pic { get; set; }
        public string duedate { get; set; }
        public string detail { get; set; }
    }
}
```

2. Create a Folder named `Data` and add a class called ApplicationDbContext
   - type `ctor + tab tab` to create construction method
```c#
namespace TaskManagement.Data
{
    public class ApplicationDbContext : DbContext
    {
        //type ctor + tab tab
        public ApplicationDbContext(DbContextOptions<ApplicationDbContext>options): base(options)
        {

        }

        // type prop + tab tab
        // Projcet entity
        public DbSet<Project> Project { get; set; }

    }
}
```

3. add the following in the `appsettings.json`
```json
"ConnectionStrings": {
    "DefaultConnection" : "Server =.;Database=ptr;Trusted_Connection=True;MultipleActiveResultSets=True"
  },
```

4. add a services `AddDbContext`  in the `Startup.cs`
```c#
   public void ConfigureServices(IServiceCollection services)
   {
       services.AddDbContext<ApplicationDbContext>(options =>
       options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));

       services.AddControllersWithViews();
   }
```

5.Install NuGet package
  - Install Microsoft.EntityFrameworkCore.Tools
  - PM> add-migration addCategoryToDatabase

6. After that the system will add a folder called `Migrations` with the following class for you
```c#
namespace TaskManagement.Migrations
{
    public partial class addCategoryToDatabase : Migration
    {
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.CreateTable(
                name: "Project",
                columns: table => new
                {
                    Id = table.Column<int>(type: "int", nullable: false)
                        .Annotation("SqlServer:Identity", "1, 1"),
                    name = table.Column<string>(type: "nvarchar(max)", nullable: true),
                    pic = table.Column<string>(type: "nvarchar(max)", nullable: true),
                    duedate = table.Column<string>(type: "nvarchar(max)", nullable: true),
                    detail = table.Column<string>(type: "nvarchar(max)", nullable: true)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_Project", x => x.Id);
                });
        }

        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropTable(
                name: "Project");
        }
    }
}
```

7. Type `update-database` in the `package manager console` to push this migration to the database
``` 
PM> update-database
```

[home](#Home)
# Adding-data-via-the-DbContext
```c#
ProductSpec productspec = new ProductSpec();
productspec.ProductCode = "abc";
_context.ProductSpecs.Add(productspec);
_context.SaveChanges();
```
```c#
_context.ProductSpecs.Add(new ProductSpec { 
   ProductCode = "I love u"
});
_context.SaveChanges();
```

[home](#Home)
# Delete-data-via-the-DbContext
```c#
ProductSpec productSpec = _context.ProductSpecs.First(a => a.ProductSpecId == 2);
_context.ProductSpecs.Remove(productspec);
_context.SaveChanges();
```

[home](#Home)
# Modifying-data-via-the-DbContext
```c#
ProductSpec productSpec = _context.ProductSpecs.First(a => a.ProductSpecId == 2);
productSpec.ProductCode = "yyy";
_context.SaveChanges();

return _context.ProductSpecs.ToList();
```
[home](#Home)
# EF-migration-show-empty-Up-Down-methods
-While rolling back an existing EF Core Data Context back to empty.<br>
 to solve this problem remove the `ApplicationDbContextModelSnapshot`<br>
 that accompanied the migrations.










