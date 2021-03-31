### home

### 1. History
  - Starting in 1997 (beginning of the Dot-Com Bubble) there was a huge push away from fat client desktop applications and a migration toward browser based web application.
  - ASP.NET was Microsoft's answer in 2002(end of Dot-com era) to Sun's maturing Enterprise Java Platform.
  - ASP.NET replaced the Classic ASP(Active Server Pages) technology. ASP -> ASP.NET
  - An ASP.NET page is web page that contains a mix of HTML markup and dynamic ASP markup
  - An ASP.NET is run on the server, combining the static HTML code, and updating the dynamic ASP elements to produce a final HTML page
  - An ASP.NET web page is also referred as Web Forms.
  - ASP.NET Core is Full Stack it run on Back End and Front End (Database, Business Logic, HTML)
  - ASP.NET Core can be combined with popular front-end services like angular, react, Vue and Mobile apps
  - It is a very flexible programming environment you can choose to work on separately on back end or front end or both together
  - Models Views and Controllers (MVC)
    ||||
    |---|---|---|
    |Model|classes (objects) |manages the behavior and data
    |View|web page (Razor HTML); | manages the display of data
    |Controller|connects models, business logic and web pages. | handles page events and navigation between pages
    - The MVC design pattern helps to enforce `separation of concerns` to help you avoid mixing presentation logic, business logic, and data access logic together.
  - The overview of MVC
    [User] ------> [Router] router will look at the url send by user (www.site.com/orders?date=today)
    [Router]-----> [Controller] router send the information `routes(name:"Orders", url:"{Orders}")` to controller 
    [Controller]-->[Model] controller will order to model to create a list of order `Orders oList = Store.getOrders(today)`
    [Model]------->[Database] Model will make request to the database to get the data `SELECT + FROM orders WHERE date = 'today'`
    [Database]---->[Model]--->[Controller] controller now will have a list of data from the datatabse `Oders oList=Store.getOrders(today)`
    [Conroller]--->[View] controller will show the list in the html of view `Get View("showOrders.html", oList)` and generate a list in html form
```html
<h1>orders</h1>
<ul>
  <li>oList(1)</li>
  <li>oList(2)</li>
</ul>
```

[home](#home)
### 2. Database Setup:
   |||
   |---|---|
   |DATA ACCESS OBJECT (DAO)|OBJECT RELATIONAL MAPPER(O)|
   |・Manually crate tables|・Allow the computer to generate database table based on classes defined in the application|
   |・Traditional method of database access|・Database is updated using migrations.|
   |・Write your own SQL statements|・Entity Framework is Microsoft' ORM.|
   |・Database managers(DBA's) usually prefer DAOs.|・Simple for basic applications.|
   |・Provides more visibility on finding problems.||

[home](#home)
###












 