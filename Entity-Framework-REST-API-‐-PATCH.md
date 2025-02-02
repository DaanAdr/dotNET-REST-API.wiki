# Database logic
First create an interface for the databaseLogic class, or use one that already exists. This will allow us to create multiple implementations of the databaseLogic. Multiple versions, or once using different ORM for example. It furthermore make it easier to Unit Test.
```C#
public interface IAuthorDatabaseLogic
{
    Task<Author> PatchAsync(Author author);
}
```

<br>

Then create a new class that will hold your databaselogic, or use the one that already exists. Then have the constructor instantiate the global variable for the dbContext class you created during setup. This should look something like this:
```C#
public class AuthorDatabaseLogic
{
    private readonly AppDbContext _dbContext;

    public AuthorDatabaseLogic(AppDbContext appDbContext)
    {
        _dbContext = appDbContext;
    }
}
```

<br>

Then create a function that will post the data to the database.
```C#
public async Task<Author> PatchAsync(Author author)
{
    _dbContext.Author.Update(author);
    await _dbContext.SaveChangesAsync();
    return author;
}
```

<br>

Lastly, make the DatabaseLogic class available for Dependency Injection in `Program.cs`.
```C#
builder.Services.AddScoped<IAuthorDatabaseLogic, AuthorDatabaseLogic>();
```

<br>

## DTO
Because the DTO for the `POST` made all properties required, something that isn't necessary for a `PATCH` request, we need to create a new DTO. In this DTO, the properties should be nullable. This way, the user only has to provide the data that needs to be updated.
```C#
public class AuthorPatchDTO
{
    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Firstname can only contain letters.")]
    public string? Firstname { get; set; }  //Nullable to avoid property required error messages

    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Surname can only contain letters.")]
    public string? Surname { get; set; }
}
```

<br>

## Business logic
Next create an interface for the logic class, or use one that already exists.
```C#
public interface IAuthorLogic
{
    Task<Author> PatchAsync(string id, AuthorPatchDTO author);
}
```

<br>

Then create a logic class, or use the one that already exists. This class will execute the database function, and morph the data should this be required. Similar to the databaselogic class, the constructor for this class should instantiate the databaselogic interface as a global variable. This should look as follows:
```C#
public class AuthorLogic: IAuthorLogic
{
    private readonly IAuthorDatabaseLogic _dbLogic;

    public AuthorLogic(IAuthorDatabaseLogic databaseLogic)
    {
        _dbLogic = databaseLogic;
    }
}
```

<br>

Then create a function that will execute the database function
```C#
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
    if(authorPatch.Firstname != null)
    {
        author.Firstname = authorPatch.Firstname;
    }

    //Patch surname if necessary
    if(authorPatch.Surname != null)
    {
        author.Surname = authorPatch.Surname;
    }
}
```
This calling function should contain a try-catch block. We want to capture exceptions here, as it allows us to log them. We don't want to do that in the controller, we want to seperate those responsibilities.

Furthermore, we'll have to search for the existing record ourselves. This is so we can pluck all the other data from it when we go to update the record with the new data.

<br>

Lastly, make the Logic class available for Dependency Injection in `Program.cs`.
```C#
builder.Services.AddScoped<IAuthorLogic, AuthorLogic>();
```

<br>

## Controller
Lastly we want to create a controller, that houses an endpoint for the query, or use an existing one. In this controller we once again have a constructor that instantiates a global variable. This time it instantiates the logic interface. This should look something like this:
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

Then create a function that will serve as the endpoint for the `PATCH` request.
```C#
[HttpPatch("{id}")]
[ProducesResponseType(typeof(Author), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(string), StatusCodes.Status400BadRequest)]
[ProducesResponseType(typeof(string), StatusCodes.Status404NotFound)]
[ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
public async Task<IActionResult> PatchAsync(string id, [FromBody] AuthorPatchDTO author)
{
    //Automatic validation of the AuthorDTO based on data annotations
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    try
    {
        Author response = await _authorLogic.PatchAsync(id, author);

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
```
This function gets the DataAnnotations to indicate this is a `PATCH` request. As well as annotations for the statuscodes it could return. This is for the Swagger documentation.