# Table of Contents
- [Setup database](#set-up-initial-database-connection)
- [Entities (Models)](#creating-entities-models)
- [Migration](#create-migration-file-and-apply-it-to-the-database)
- [Database/Repository logic](#databaserepository-logic)
    - [Interface](#databaserepository-interface)
    - [Repository class](#databaserepository-logic-class)
    - [Registering Repository class](#registering-repository-class)
- [Business logic](#business-logic)
    - [Interface](#business-interface)
    - [Logic class](#business-logic-class)
    - [Registering Logic class](#business-logic-dependency-injection)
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

### Add Entity to DbContext
In order for Entity Framework to create the table for, and work with the table belonging to the entity you created. It needs to be added to the `AppDbContext`. This can be done by placing the following under the constructor:
```C#
public DbSet<Entity> 'Plural of entity' { get; set; }

# Example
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

# Database/Repository logic
## Database/Repository Interface
First create an interface for the databaseLogic class, or use one that already exists. This will allow us to create multiple implementations of the databaseLogic. Multiple versions, or once using different ORM for example. It furthermore make it easier to Unit Test.
```C#
public interface IAuthorDatabaseLogic
{
    Task<List<Author>> GetAllAsync();

    Task<Author?> GetByIdAsync(Guid id);

    Task<Author> PostAsync(Author author);

    Task<Author> PatchAsync(Author author);

    Task<bool> DeleteAsync(Guid id);
}
```

<br>

## Database/Repository logic class
Then create a new class that will hold your databaselogic, or use the one that already exists. Then have the constructor instantiate the global variable for the dbContext class you created during setup. This should look something like this:
```C#
public class AuthorDatabaseLogic : IAuthorDatabaseLogic
{
    private readonly AppDbContext _dbContext;

    public AuthorDatabaseLogic(AppDbContext appDbContext)
    {
        _dbContext = appDbContext;
    }
}
```

<br>

Then populate the repository with function that actually interact with the database. The endresult will look something like this.
```C#
public class AuthorDatabaseLogic : IAuthorDatabaseLogic
{
    private readonly AppDbContext _dbContext;

    public AuthorDatabaseLogic(AppDbContext appDbContext)
    {
        _dbContext = appDbContext;
    }

    public async Task<List<Author>> GetAllAsync()
    {
        return await _dbContext.Author.AsNoTracking().ToListAsync();
    }

    private async Task<Author?> GetByNameAsync(Author author)
    {
        return await _dbContext.Author.FirstOrDefaultAsync(a => a.Firstname == author.Firstname && a.Surname == a.Surname);
    }

    public async Task<Author?> GetByIdAsync(Guid id)
    {
        return await _dbContext.Author.FindAsync(id);
    }

    public async Task<Author> PostAsync(Author author)
    {
        //Check if author already exists
        Author? foundAuthor = await GetByNameAsync(author);

        //Return found author
        if (foundAuthor != null)
        {
            return foundAuthor;
        }

        //Create new author if none were found
        _dbContext.Author.Add(author);
        await _dbContext.SaveChangesAsync();
        return author;
    }

    public async Task<Author> PatchAsync(Author author)
    {
        _dbContext.Author.Update(author);
        await _dbContext.SaveChangesAsync();
        return author;
    }

    public async Task<bool> DeleteAsync(Guid id)
    {
        Author? author = await GetByIdAsync(id);

        if (author != null) 
        {
            _dbContext.Author.Remove(author);
            await _dbContext.SaveChangesAsync();

            return true;
        }

        throw new KeyNotFoundException($"Author with ID {id} not found.");
    }
}
```
AsNoTracking makes this function a readonly function, making it more efficient

<br>

## Registering Repository class
Lastly, make the DatabaseLogic class available for Dependency Injection in `Program.cs`.
```C#
builder.Services.AddScoped<IAuthorDatabaseLogic, AuthorDatabaseLogic>();
```

<br>

# Business logic
## Business Interface
Next create an interface for the logic class, or use one that already exists.
```C#
public interface IAuthorLogic
{
    Task<List<Author>> GetAllAsync();

    Task<Author> PostAsync(AuthorPostDTO author);

    Task<Author> PatchAsync(string id, AuthorPatchDTO author);

    Task<bool> DeleteAsync(string id);
}
```

<br>

## Business logic class
Then create a logic class, or use the one that already exists. This class will execute the database function, and morph the data should this be required. Similar to the databaselogic class, the constructor for this class should instantiate the databaselogic interface as a global variable. This should look as follows:
```C#
public class AuthorLogic : IAuthorLogic
{
    private readonly IAuthorDatabaseLogic _dbLogic;

    public AuthorLogic(IAuthorDatabaseLogic databaseLogic)
    {
        _dbLogic = databaseLogic;
    }
}
```

<br>

Then create a function that will call the functions in the Repository
```C#
public class AuthorLogic : IAuthorLogic
{
    private readonly IAuthorDatabaseLogic _dbLogic;

    public AuthorLogic(IAuthorDatabaseLogic databaseLogic)
    {
        _dbLogic = databaseLogic;
    }

    public async Task<List<Author>> GetAllAsync()
    {
        try
        {
            return await _dbLogic.GetAllAsync();
        }
        catch (Exception)
        {
            //TODO Log the error

            throw;
        }
    }

    public async Task<Author> PostAsync(AuthorPostDTO author)
    {
        try
        {
            Author newAuthor = ConvertPostDtoToEntity(author);

            return await _dbLogic.PostAsync(newAuthor);
        }
        catch (Exception)
        {
            //TODO Log the error

            throw;
        }
    }

    private Author ConvertPostDtoToEntity(AuthorPostDTO author)
    {
        Author newAuthor = new Author()
        {
            Firstname = author.Firstname,
            Surname = author.Surname,
        };

        return newAuthor;
    }

    public async Task<Author> PatchAsync(string id, AuthorPatchDTO authorPatch)
    {
        try
        {
            //Find author at ID
            Author? author = await _dbLogic.GetByIdAsync(Guid.Parse(id));

            //If no author found, return error
            if (author == null)
            {
                throw new KeyNotFoundException($"Author with ID {id} not found.");
            }

            //Apply changes from patchDTO
            ApplyPatchData(author, authorPatch);

            //Save patch data to database
            return await _dbLogic.PatchAsync(author);
        }
        catch (Exception)
        {
            //TODO Log the error

            throw;
        }
    }

    /// <summary>
    /// Apply the data in authorPatch to author
    /// </summary>
    /// <param name="author">The object to patch</param>
    /// <param name="authorPatch">Data to patch author with</param>
    private void ApplyPatchData(Author author, AuthorPatchDTO authorPatch)
    {
        //Patch firstname if necessary
        if (authorPatch.Firstname != null)
        {
            author.Firstname = authorPatch.Firstname;
        }

        //Patch surname if necessary
        if (authorPatch.Surname != null)
        {
            author.Surname = authorPatch.Surname;
        }
    }

    public async Task<bool> DeleteAsync(string id)
    {
        try
        {
            return await _dbLogic.DeleteAsync(Guid.Parse(id));
        }
        catch (Exception)
        {
            //TODO Log the error

            throw;
        }
    }
}
```
These calling functions should contain try-catch blocks. We want to capture exceptions here, as it allows us to log them. We don't want to do that in the controller, we want to seperate those responsibilities.

<br>

## Registering Logic class
Lastly, make the Logic class available for Dependency Injection in `Program.cs`.
```C#
builder.Services.AddScoped<IAuthorLogic, AuthorLogic>();
```

<br>

# Controller
Lastly we want to create a controller, that houses an endpoint for the query, or use an existing one. In this controller we once again have a constructor that instantiates a global variable. This time it instantiates the logic class interface. This should look something like this:
```C#
[ApiController]
[Route("[controller]")]
public class AuthorController : Controller
{
    private readonly IAuthorLogic _logic;

    public AuthorController(IAuthorLogic authorLogic)
    {
        _logic = authorLogic;
    }
}
```
Furthermore, the controller is decorated with some DataAnnotations, to indicate that its a controller. This also automatically generates some API routes.

<br>

Then create a function that will serve as the endpoint for the HTTP requests, and call the logic functions.
```C#
[ApiController]
[Route("[controller]")]
public class AuthorController : Controller
{
    private readonly IAuthorLogic _logic;

    public AuthorController(IAuthorLogic authorLogic)
    {
        _logic = authorLogic;
    }

    [HttpGet]
    [ProducesResponseType(typeof(List<Author>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> GetAllAsync()
    {
        try
        {
            List<Author> authors = await _logic.GetAllAsync();
            return Ok(authors);
        }
        catch (Exception)
        {
            return StatusCode(StatusCodes.Status500InternalServerError);
        }
    }

    [HttpPost]
    [ProducesResponseType(typeof(Author), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(string), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> PostAsync([FromBody]AuthorPostDTO author)
    {
        try
        {
            Author response = await _logic.PostAsync(author);

            return Created(nameof(PostAsync), response);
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
    public async Task<IActionResult> PatchAsync(string id, [FromBody] AuthorPatchDTO author)
    {
        try
        {
            Author response = await _logic.PatchAsync(id, author);

            return Ok(response);
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(ex.Message);
        }
        catch (Exception)
        {
            return StatusCode(StatusCodes.Status500InternalServerError);
        }
    }

    [HttpDelete("{id}")]
    [ProducesResponseType(typeof(Author), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(string), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> DeleteAsync(string id)
    {
        try
        {
            await _logic.DeleteAsync(id);

            return Ok("Author deleted!");
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(ex.Message);
        }
        catch (Exception)
        {
            return StatusCode(StatusCodes.Status500InternalServerError);
        }
    }
}
```
<br>

## Input validation
Because of the DataAnnotations used in the DTO's, the input is checked automatically. But we can do better than that. See: [Entity Framework - Validation Filter](https://github.com/DaanAdr/dotNET-Book-App-API/wiki/Entity-Framework-%E2%80%90-Validation-Filter).

