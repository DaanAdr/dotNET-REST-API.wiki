# Table of Contents
- [Setup database](#set-up-initial-database-connection)
- [Entities (Models)](#creating-entities-models)
- [Migration](#create-migration-file-and-apply-it-to-the-database)
- [Request and Response models](#request-and-response-models)
- [Controller](#controller)

<br>

# Set up initial database connection
First there are three NuGet packages that need to be installed. This can be done via `Tools` > `NuGet Package Manager` > `Manage NuGet Packages For Solution...`. The package that need to be installed are:
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.Tools (This is to perform migrations)
- Microsoft.EntityFrameworkCore.\<database> (Here you need to pick the database your project is going to use)

Add the connection string to `appsettings.json`. This should look something like this:
```
{
    "DBConnectionString": "Server=localhost;Database={Database name};User Id={user name};Password={password};TrustServerCertificate=true;",
    "Logging": 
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

### Add Entity to DbContext
In order for Entity Framework to create the table for, and work with the table belonging to the entity you created. It needs to be added to the `AppDbContext`. This can be done by placing the following under the constructor:
```C#
public DbSet<Entity> 'Plural of entity' { get; set; }
```
For example
```C#
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
            
    }

    public DbSet<Genre> Genres { get; set; }
    public DbSet<Author> Author { get; set; }
}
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

# Request and Response models
In order to hide our EF Model from the users of our API, it is useful to request a different class as user input or as return value. Furthermore, Data Annotations can be used on Request models for automatic input validation. These files are just classes, that get populated with properties.
```c#
public class AuthorPostDTO
{
    [Required(ErrorMessage = "Firstname is required.")]
    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Firstname can only contain letters.")]
    public string Firstname { get; set; }

    [Required(ErrorMessage = "Surname is required.")]
    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Surname can only contain letters.")]
    public string Surname { get; set; }
}
```

<br>

# Controller
Lastly we want to create a controller. This houses the endpoints for the API.
```C#
[ApiController]
[Route("[controller]")]
public class AuthorController : Controller
{
    private readonly AppDbContext _dbContext;

    public AuthorController(AppDbContext appDbContext)
    {
        _dbContext = appDbContext;
    }

    [HttpGet]
    [ProducesResponseType(typeof(List<Author>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> GetAllAsync()
    {
        try
        {
            List<Author> authors = await _dbContext.Author.AsNoTracking().ToListAsync();

            List<AuthorGetDTO> dtos = authors.Select(a => new AuthorGetDTO
            {
                Id = a.Id,
                Firstname = a.Firstname,
                Surname = a.Surname
            }).ToList();

            return Ok(dtos);
        }
        catch (Exception)
        {
            // TODO: Log the exception
            return StatusCode(StatusCodes.Status500InternalServerError, "An error occurred while retrieving authors. Please try again later.");
        }
    }

    [HttpPost]
    [ProducesResponseType(typeof(Author), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(string), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> PostAsync([FromBody]AuthorPostDTO author)
    {
        try
        {
            Author authorEntity = new Author
            {
                Firstname = author.Firstname,
                Surname = author.Surname
            };

            _dbContext.Author.Add(authorEntity);
            await _dbContext.SaveChangesAsync();

            //return Created(nameof(PostAsync), response);
            return CreatedAtAction(nameof(PostAsync), new AuthorGetDTO
            {
                Id = authorEntity.Id,
                Firstname = authorEntity.Firstname,
                Surname = authorEntity.Surname
            });
        }
        catch (Exception)
        {
            return StatusCode(StatusCodes.Status500InternalServerError);
        }
    }

    [HttpPatch("{id}")]
    [ProducesResponseType(typeof(Author), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(string), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(typeof(string), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> PatchAsync(int id, [FromBody] AuthorPatchDTO author)
    {
        try
        {
            Author? authorToPatch = await _dbContext.Author.FindAsync(id);

            // Check if the author was found
            if (author == null)
            {
                return NotFound($"Author with ID {id} not found.");
            }

            // Update only the fields that are provided in the request
            if (!string.IsNullOrWhiteSpace(author.Firstname)) authorToPatch!.Firstname = author.Firstname;
            if (!string.IsNullOrWhiteSpace(author.Surname)) authorToPatch!.Surname = author.Surname;

            _dbContext.Update(authorToPatch!);
            await _dbContext.SaveChangesAsync();

            return Ok(true);
        }
        catch (Exception)
        {
            return StatusCode(StatusCodes.Status500InternalServerError);
        }
    }

    [HttpDelete("{id}")]
    [ProducesResponseType(typeof(Author), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(string), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(typeof(string), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> DeleteAsync(int id)
    {
        try
        {
            Author? author = await _dbContext.Author.FindAsync(id);

            // Check if the author was found
            if (author == null)
            {
                return NotFound($"Author with ID {id} not found.");
            }

            // Remove the author
            _dbContext.Author.Remove(author);
            await _dbContext.SaveChangesAsync(); // Ensure changes are saved

            return Ok(true);
        }
        catch (Exception)
        {
            return StatusCode(StatusCodes.Status500InternalServerError);
        }
    }
}
```