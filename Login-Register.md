### home

1. ProjectName -> Add -> `New Scaffolded Item` -> `Identity` -> Add -> Select an existing layout `_Layout.cshtml` ->
   tick `Account\Login` and `Account\Register` -> New Data Context class named it `AuthSystem.Data.AuthDbCOntext` ->
   New user class type `ApplicationUser` -> Add
   - The above will create a folder called Areas->Identity - Data and - Pages for you

2. Next Edit the `Startup.cs`
   - under `ConfigureServices(IServiceCollection services)`
     ```c#
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddDbContext<ApplicationDbContext>(options =>
                options.UseSqlServer(
                    Configuration.GetConnectionString("DefaultConnection")));
            services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true)
                .AddEntityFrameworkStores<ApplicationDbContext>();
            services.AddControllersWithViews();
            services.AddRazorPages();
        }
     ```
     - under `Configure`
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

            app.UseAuthentication();
            app.UseAuthorization(); //add this

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllerRoute(
                    name: "default",
                    pattern: "{controller=Home}/{action=Index}/{id?}");
                endpoints.MapRazorPages(); //add this
            });
        }
    ```   

[home](#home) 
3. To show the `Log in` page and `Register` page together in the dash control header layout
   - and a `layout` in folder `Pages`
   - right click on `Pages` -> Add -> New Item -> Select Razor Layout and name it as `_AuthLayout.cshtml`
   - And input the following content inside it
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
                              <a class="nav-link" href="/Identity/Account/Login">Sign In</a>
                          </li>
                          <li class="nav-item">
                              <a class="nav-link" href="/Identity/Account/Register">Sign Up</a>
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
4. Register.cshtml
   ```cshtml

   ```

[home](#home) 
5. `_LoginPartial.cshtml` - show user is logged in or not status


[home](#home) 
6. Show the partial view into our main layout with `<partial name="_LoginPartial.cshtml"/>` as below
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









 








