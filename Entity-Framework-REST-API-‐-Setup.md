# Set up initial database connection
First there are three NuGet packages that need to be installed. This can be done via `Tools` > `NuGet Package Manager` > `Manage NuGet Packages For Solution...`. The package that need to be installed are:
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.Tools (This is to perform migrations)
- Microsoft.EntityFrameworkCore.\<database> (Here you need to pick the database your project is going to use)

Add the connection string to `appsettings.json`. This should look something like this:
```
{
    "DBConnectionString": "Server=localhost;Database=BookDB;User Id=sa;Password=Pwd1234!;TrustServerCertificate=true;",
    "Logging": {
    ...
}
```

<br>

Then create the class `AppDbContext`, which inherits from the `DbContext` class. This will look as follows:
```C#
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
            
    }
}
```

<br>

Make sure that `AppDbContext` can get the connection string. This is done in `Program.cs`, using the following statement:
```C#
builder.Services.AddDbContext<AppDbContext>(optionsBuilder =>
{
    optionsBuilder.UseSqlServer(builder.Configuration["DBConnectionString"]!);
});
```

<br>

# Creating Entities (Models)
In order to create an entity, create a new `class` in the folder you intend to store your entities. Then decorate the class with properties. Visual Studio can generate templates for this by typing `prop` and then hitting tab. The entity should end up looking something like this:

```C#
internal class Genre
{
    [Key]
    public Guid Id { get; set; }
    public string GenreName { get; set; }
}
```
Should this entity have a relationship with another entity, see `Eager loading.md`.

<br>

## Add Entity to DbContext
In order for Entity Framework to create the table for, and work with the table belonging to the entity you created. It needs to be added to the `AppDbContext`. This can be done by placing the following under the constructor:
```C#
public DbSet<Entity> 'Plural of entity' { get; set; }

//Example
public DbSet<Genre> Genres { get; set; }
```

<br>

`AppDbContext` should end up looking something as follows:
```C#
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
            
    }

    DbSet<Genre> Genres { get; set; }
}
```

<br>

# Create migration file and apply it to the database
To create a migration file, simply run the following command in a terminal: `dotnet-ef migrations add <migration name>`

Should you get an error about the command not being recognized or executed. You might need to install it further by running the following command: `dotnet tool install --global dotnet-ef --version 9.*`. Do take care to replace the version number with the version number of .NET you're running.

Once the migration file has been created, apply it to the databse by running the command: `dotnet-ef database update`.

<br>

# Seed the database (Optional)
In order to seed data to the database, coverride the `OnModelCreating` method and instruct the entity it should contain the provided data.
```C#
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Genre>().HasData(
        new Genre
        {
            Id = Guid.Parse("f47ac10b-58cc-4372-a567-0e02b2c3d479"),
            GenreName = "Fantasy"
        },
        new Genre
        {
            Id = Guid.Parse("7369fec7-9646-42b4-8266-bfce860e7ead"),
            GenreName = "Science Fiction"
        }
    );
}
```

Then create another migration file, and apply the migration to the database.