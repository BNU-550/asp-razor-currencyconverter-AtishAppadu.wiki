# ASP.net Web Apps Logbook 2

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

ASP.NET Core 5.0 Razor Pages Movies Tutorial

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate 

### Homepage 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/Razer%20movie%20page%201%20(Name).png)

### Add A movie 
![]( https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/Razor%20Add%20a%20movie%20.png)

### Details a movie 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/Razor%20Details%20page%20.png)

### Edit a movie 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/Razor%20Edit%20page%20.png) 

### Delete a movie 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/Razor%20Delete%20page%20.png)

### Movie List 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/Razor%20Movie%20List%20.png) 

*Github link*
[https://github.com/BNU-550/asp-mvc-movies-AtishAppadu/tree/master]

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

ASP.NET Core 5.0 MVC Movies Tutorial

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate 

[https://github.com/BNU-550/asp-razor-movies-AtishAppadu/tree/master] 

### HomePage 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/MVC%20Homepage%20.png)

### Add A Movie 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/MVC%20Add%20a%20Movie%20.png) 

### Favourite Movie List 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/MVC%20movie%20list%20.png) 

### Edit page 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/MVC%20Edit%20CRUD%20Page.png) 

### Details page 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/MVC%20Details%20CRUD%20page%20.png)

### Delete Page 
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/MVC%20Delete%20CRUD%20page%20.png) 

### CRUD code
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/MVC%20CRUD%20Code.png) 




## Task 3 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[https://github.com/BNU-550/asp-mvc-contoso-AtishAppadu.git]
![](https://github.com/BNU-550/asp-razor-currencyconverter-AtishAppadu/blob/main/mvc%20contoso%20homepage%20.png) 

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

_Answer_: 

It can reduce development time and cost. 

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

_Answer_ 

### Database First : 

If you already have a database, Visual Studio's Entity Framework designer may create a data model for you, consisting of classes and properties that correspond to actual database objects like tables and columns. An.edmx file stores information about your database structure (store schema), data model (conceptual model), and mapping between them in XML. The Entity Framework designer includes a graphical user interface for viewing and editing the.edmx file. 

### Models First : 

If a database hasn't been created yet, use the Entity Framework graphical designer in Visual Studio to create a model in an.edmx file. The Entity Framework designer can then generate DDL (data definition language) commands to create the database after the model is complete. The.edmx file stores model and mapping information in the same way that the Database First file does.

### Code First : 

You can utilise the Entity Framework without using the designer or an.edmx file whether or not you have an existing database. You can create your own classes and properties that correspond to tables and columns if you don't have access to a database. Entity Framework tools can produce classes and properties that correlate to existing tables and columns if you have a database. Convention and a specific mapping API handle the mapping between the store schema and the conceptual model provided by your code. You can use Code First Migrations to automate the process of deploying the database to production if you let Code First generate the database. When your data model changes, migrations can also automate the deployment of database schema changes to production.

### Conclusion : 

Unless you wish to employ a graphical designer to represent database items and relationships, code first for new development. Only Database First and Model First are supported by the Entity Framework designer. Consider how you want to manage modifications to the data model after you create the database, as well as how you want to deploy the database and deploy updates to it before you choose Database First or Model First. Code First Migrations streamlines the process of implementing and deploying data model-driven database schema changes. The benefits of Code First Migrations may have more benefits of using the Entity Framework designer.

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

_Answer_ 

Code First