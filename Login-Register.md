### home
|Item|Create a custom input field for the Register form:|
|---|---|
| ■ [Manually Add the Identity](#Manually-Add-Identity)||
| ■ [Configuration for PostgreSQL](#PostgreSQL-Configuration)||
| ■ [Modify Login Layout](#Modify-Login-Layout)||
| ■ [Add LoginPartial View](#Add-LoginPartial-View)||
| ■ [Setup Additional Fields](#Setup-Additional-Fields)||
| ■ [Prevent the Unauthorize Login](#Prevent-Unauthorize-Login)||
| ■ [Update Database](#Update-Database)|Create Database and Table|

### Manually-Add-Identity
1. ProjectName -> Add -> `New Scaffolded Item` -> `Identity` -> Add -> Select an existing layout `_Layout.cshtml` ->
   tick `Account\Login` and `Account\Register` -> New Data Context class named it `AuthSystem.Data.AuthDbCOntext` ->
   New user class type `ApplicationUser` -> Add
   - The above will create a folder called Areas->Identity - Data and - Pages for you

### PostgreSQL-Configuration 
   - Edit the `Startup.cs` under `ConfigureServices(IServiceCollection services)`
     ```c#
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddControllersWithViews();
            services.AddRazorPages(); // add this line
        }
     ```
     - under `Configure`<br>
        - add 'app.UseAuthentication();'<br>
        - add 'endpoints.MapRazorPages();' this it important otherwise cannot find the link
     ```c#
        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
                app.UseDatabaseErrorPage();
            }
            else
            {
                app.UseExceptionHandler("/Home/Error");
                app.UseHsts();
            }
            app.UseHttpsRedirection();
            app.UseStaticFiles();

            app.UseRouting();

            app.UseAuthentication();//add this line
            app.UseAuthorization(); 

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllerRoute(
                    name: "default",
                    pattern: "{controller=Home}/{action=Index}/{id?}");

                endpoints.MapRazorPages(); //add this line 
            });
        }
    ```   

- set the ConnectionStrings at `appsettings.json` setting for PostgreSQL database
```json
   "ConnectionStrings": {
    "AuthDbContextConnection": 
      "Server=localhost;Port=5432;Database=limauth;User Id=ptr;Password=ptr"
  }
```
- set the ConnectionStrings at `appsettings.json` setting for SQLlocalDB
```json
   "ConnectionStrings": {
    "AuthDbContextConnection": "Server=(localdb)\\MSSQLLocalDB;Database=LimAuthDB;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
```
- Remove the `Micorosoft.EntityFrameworkCore.SqlServer` from the Packages under Dependencies
- Add the PostgreSQL packages: 
  - `Microsoft.EntityFrameWorkCore.Tools(5.0.4)` Must version 5 and above
  - `Microsoft.AspNetCore.Identity.UI` Must remain at version 3.1
  - Install 'Npgsql.EntityFrameworkCore.PostgreSQL(5.0.1)'
  - right click on the project in the solution explorer
  - click on Manage NuGet Packages...
  - Navigate to the Browse menu and search for `Npgsql.EntityFrameWorkCore.PostgreSQL` and install it.

- Edit the `IdentityHostingStartup.cs` 
   - add the services.AddDbContext as below  
```c#
    builder.ConfigureServices((context, services) => {
      services.AddDbContext<AuthDbContext>(options =>
            options.UseNpgsql(
            context.Configuration.GetConnectionString("AuthDbContextConnection"))
    );
```
   - set the `options.SignIn.RequireConfirmedAccount = false ` to false if you not going to signin via confirm your email account
```c#
     services.AddDefaultIdentity<ApplicationUser>(options => options.SignIn.RequireConfirmedAccount = false)
                    .AddEntityFrameworkStores<AuthDbContext>();
```

[home](#home) 
### Modify-Login-Layout
3. To show the `Log in` page and `Register` page together in the dash control header layout
   - and a `layout` in folder `Pages`
   - right click on `Pages` -> Add -> New Item -> Select Razor Layout and name it as `_AuthLayout.cshtml`
   - And input the following content inside it
   - ***you must use ~ *** in the link address
   ```cshtml
      @{
          Layout = "/Views/Shared/_Layout.cshtml";
      }
      <div class="row">
          <div class="col-md-6 offset-md-3">
              <div class="card login-logout-tab" >
                  <div class="card-header">
                      <ul class="nav nav-tabs card-header-tabs">
                          <li class="nav-item">
                              <a class="nav-link" href="~/Identity/Account/Login">Sign In</a>
                          </li>
                          <li class="nav-item">
                              <a class="nav-link" href="~/Identity/Account/Register">Sign Up</a>
                          </li>
                      </ul>
                  </div>
                  <div class="card-content">
                      <div class="row">
                          <div class="col-md-12" style="margin:20px">
                              @RenderBody()
                          </div>
                      </div>
                 </div>
              </div>
          </div>
      </div>
      @section Scripts{
          @RenderSection("Scripts", required: false)
         <script>
             jQuery(function () {
                var current = location.pathname;
                jQuery(".nav-tabs li a").each(function () {
                     var $this = jQuery(this);
            
                    if (current.indexOf($this.attr("href")) !== -1) {
                       $this.addClass("active");
                    }
               })
            })
        </script>
      }
   ```

[home](#home) 

- Register.cshtml
   ```cshtml
      @page
      @model RegisterModel
      @{
          ViewData["Title"] = "Register";
          Layout = "~/Areas/Identity/Pages/_AuthLayout.cshtml";
      }
        <form asp-route-returnUrl="@Model.ReturnUrl" method="post">
            <div asp-validation-summary="All" class="text-danger"></div>
            <div class="row">
                <div class="col-md-5">
                    <label asp-for="Input.Name"></label>
                    <input asp-for="Input.Name" class="form-control" />
                    <span asp-validation-for="Input.Name" class="text-danger"></span>
                </div>
                <div class="col-md-5">
                    <label asp-for="Input.Department"></label>
                    <input asp-for="Input.Department" class="form-control" />
                    <span asp-validation-for="Input.Department" class="text-danger"></span>
                </div>
            </div>
            <div class="row">
                <div class="col-md-5">
                    <label asp-for="Input.Email"></label>
                    <input asp-for="Input.Email" class="form-control" />
                    <span asp-validation-for="Input.Email" class="text-danger"></span>
                </div>
            </div>
            <div class="row">
                <div class="col-md-5">
                    <label asp-for="Input.Password"></label>
                    <input asp-for="Input.Password" class="form-control" />
                    <span asp-validation-for="Input.Password" class="text-danger"></span>
                </div>
                <div class="col-md-5">
                    <label asp-for="Input.ConfirmPassword"></label>
                    <input asp-for="Input.ConfirmPassword" class="form-control" />
                    <span asp-validation-for="Input.ConfirmPassword" class="text-danger"></span>
                </div>
            </div>
            <br>
            <button type="submit" class="btn btn-primary">Register</button>
        </form>
       @section Scripts {
          <partial name="_ValidationScriptsPartial" />
       }
   ```

[home](#home) 
### Add-LoginPartial-View
- `_LoginPartial.cshtml` - show after login success
```cshtml
   @using Microsoft.AspNetCore.Identity
@using TaskManagement.Areas.Identity.Data

@inject SignInManager<ApplicationUser> SignInManager
@inject UserManager<ApplicationUser> UserManager

<ul class="navbar-nav">
@if (SignInManager.IsSignedIn(User))
{
    <li class="nav-item mx-5">
        <ul class="navbar-nav flex-grow-1">
            <li class="nav-item">
                <a class="btn btn-outline-dark mx-2" asp-area="" asp-controller="Project" asp-action="Index">HOME</a>
            </li>
            <li class="nav-item">
                <a class="btn btn-outline-dark mx-2" asp-area="" asp-controller="Project" asp-action="List">PROJECT</a>
            </li>
            <li class="nav-item">
                <a class="btn btn-outline-dark mx-2" asp-area="" asp-controller="Project" asp-action="Search">Search</a>
            </li>
        </ul>
    </li>
    <li class="nav-item">
        <a id="manage" class="nav-link text-dark" asp-area="Identity" asp-page="/Account/Manage/Index" title="Manage">Hello @UserManager.GetUserName(User)!</a>
    </li>
    <li class="nav-item">
        <form id="logoutForm" class="form-inline" asp-area="Identity" asp-page="/Account/Logout" asp-route-returnUrl="@Url.Action("Index", "Home", new { area = "" })">
            <button id="logout" type="submit" class="nav-link btn btn-link text-dark">Logout</button>
        </form>
    </li>
}
</ul>
```

[home](#home) 

- Show the partial view into our main layout with `<partial name="_LoginPartial.cshtml"/>` as below
  ```cshtml
     <header>
        <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-light bg-white border-bottom box-shadow mb-3">
            <div class="container">
                <a class="navbar-brand" asp-area="" asp-controller="Home" asp-action="Index">Task Management System</a>
                <div class="navbar-collapse collapse d-sm-inline-flex flex-sm-row-reverse">
                    <partial name="_LoginPartial.cshtml"/>
                </div>
            </div>
        </nav>
    </header>
  ```

[home](#home) 
### Setup-Additional-Fields
- Add the addition input fields in the `ApplicationUser.cs` inside the `Data` folder
```c#
namespace TaskManagement.Areas.Identity.Data
{
    // Add profile data for application users by adding properties to the TaskManagementUser class
    public class ApplicationUser : IdentityUser
    {
        [PersonalData]
        [Column(TypeName = "nvarchar(100)")]
        public string Name { get; set; }

        [PersonalData]
        [Column(TypeName = "nvarchar(100)")]
        public string Department { get; set; }
    }
}
```
- for PostgreSQL database ( use `character varying` rather than `nvarchar` )
```c#
public class ApplicationUser : IdentityUser
    {
        [PersonalData]
        [Column(TypeName = "character varying(100)")]
        public string Name { get; set; }

        [PersonalData]
        [Column(TypeName = "character varying(100)")]
        public string Department { get; set; }
    }
```

[home](#home) 

9. Add these additional fiels in the `Register.cshtml.cs` as well
```c#
public class InputModel
        {
            [Required]
            [Display(Name = "Name")]
            public string Name { get; set; }

            [Required]
            [Display(Name = "Department")]
            public string Department { get; set; }

            [Required]
            [EmailAddress]
            [Display(Name = "Email")]
            public string Email { get; set; }

            [Required]
            [StringLength(100, ErrorMessage = "The {0} must be at least {2} and at max {1} characters long.", MinimumLength = 6)]
            [DataType(DataType.Password)]
            [Display(Name = "Password")]
            public string Password { get; set; }

            [DataType(DataType.Password)]
            [Display(Name = "Confirm password")]
            [Compare("Password", ErrorMessage = "The password and confirmation password do not match.")]
            public string ConfirmPassword { get; set; }
        }

        public async Task<IActionResult> OnPostAsync(string returnUrl = null)
        {
            returnUrl = returnUrl ?? Url.Content("~/");
            ExternalLogins = (await _signInManager.GetExternalAuthenticationSchemesAsync()).ToList();
            if (ModelState.IsValid)
            {
                var user = new ApplicationUser { 
                    UserName = Input.Email, 
                    Email = Input.Email,
                    Name = Input.Name,
                    Department = Input.Department
                };

                // other code block........
            }
         }
```

[home](#home) 
### Prevent-Unauthorize-Login
10. To prevent user edit the url to get to the page 
   - add the `Response.Redirect("/")` to `Login.cshtml.cs` and  `Register.cshtml.cs`
```c#
        public async Task OnGetAsync(string returnUrl = null)
        {
            if (User.Identity.IsAuthenticated)
            {
                Response.Redirect("/");
            }
            ReturnUrl = returnUrl;
            ExternalLogins = (await _signInManager.GetExternalAuthenticationSchemesAsync()).ToList();
        }
```
  - and add `[Authorize]` in the `Controller`
```c#
namespace TaskManagement.Controllers
{
    [Authorize]
    public class ProjectController : Controller
    {
       // code block
    }
}
```
[home](#home) 
### Update-Database
- Finally you need to `Add-Migration` 
```
PM> Add-Migration "Initial-Create" this will create all the relevant information for your database schema
```
- `Update-Database` to create the database and tables by sending the information in the migration folder to the PostgreSQL Database
```
PM> Update-Database
```
- after `Update-Database` you will find the database that you set in ConnectionStrings
  ```json
      "ConnectionStrings": {
          "AuthDbContextConnection": "Server=localhost;Port=5432;Database=limauth;User Id=ptr;Password=ptr"
      }
  ```
  will appear in the pgAdmin



 








