1. Open the Project Property under Debug set the Environment Variables to Product -> ASPNETCORE_ENVIRONMENT Product

2. Publish setting : `Include Local database to your project Folder` 
   - tick the Databases and Entity Framework Migrations

3. Install the .NET Core Hosting Bundle at 
   https://dotnet.microsoft.com/permalink/dotnetcore-current-windows-runtime-bundle-installer

4. Install ASP.NET Core Runtime 3.1.7 if got version problem then use 1.1.13

5. Share the permission of the folder in the server

6. Convert website folder to Application IIS Manager by right click on the folder in IIS Manager and
   select `convert to application`

7. Install SqlLocalDb at https://download.microsoft.com/download/7/c/1/7c14e92e-bdcb-4f89-b7cf-93543e7112d1/SsqlLocalDB.msi

8. Change Identity in DefaultAppPool to LocalSystem
   - right click on the application folder in IIS Manager and select `Manage Application`
   -    


