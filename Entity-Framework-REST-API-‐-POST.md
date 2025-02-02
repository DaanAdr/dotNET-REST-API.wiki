# Database logic
First create an interface for the databaseLogic class, or use one that already exists. This will allow us to create multiple implementations of the databaseLogic. Multiple versions, or once using different ORM for example. It furthermore make it easier to Unit Test.
```C#
public interface IAuthorDatabaseLogic
{
    Task<Author> PostAsync(Author author);
}
```

<br>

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

Then create a function that will post the data to the database.
```C#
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
```
Notice that this function checks if a record already exists, to avoid duplicate data. Unfortunately, Entity Framework doesn't do this by itself as of yet.

<br>

Lastly, make the DatabaseLogic class available for Dependency Injection in `Program.cs`.
```C#
builder.Services.AddScoped<IAuthorDatabaseLogic, AuthorDatabaseLogic>();
```

<br>

# DTO
The entity contains a property for the ID. This is something we want the have the database handle on it's own, so there shouldn't be an option to give this a value during a `POST` request. As such we'll have the user enter information into a DTO. The DTO also allows use to specify validation rules for the controller to validate.
```C#
public class AuthorPostDTO
{
    [Required(ErrorMessage = "Firstname is required.")]
    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Firstname can only contain letters.")]
    public string Firstname { get; set; }

    [Required(ErrorMessage = "Firstname is required.")]
    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Surname can only contain letters.")]
    public string Surname { get; set; }
}
```

<br>

# Business logic
Next create an interface for the logic class, or use one that already exists.
```C#
public interface IAuthorLogic
{
    Task<Author> PostAsync(AuthorPostDTO author);
}
```

<br>

Next create a logic class, or use the one that already exists. This class will execute the database function, and morph the data should this be required. Similar to the databaselogic class, the constructor for this class should instantiate the databaselogic interface as a global variable. This should look as follows:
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

Then create a function that will execute the database function
```C#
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
```
This calling function should contain a try-catch block. We want to capture exceptions here, as it allows us to log them. We don't want to do that in the controller, we want to seperate those responsibilities.

Furthermore, because we're working with a DTO, this function also converts the data from the DTO to the Entity.

<br>

Lastly, make the Logic class available for Dependency Injection in `Program.cs`.
```C#
builder.Services.AddScoped<IAuthorLogic, AuthorLogic>();
```

<br>

# Controller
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

Then create a function that will serve as the endpoint for the `POST` request.
```C#
[HttpPost]
[ProducesResponseType(typeof(Author), StatusCodes.Status201Created)]
[ProducesResponseType(typeof(string), StatusCodes.Status400BadRequest)]
[ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
public async Task<IActionResult> PostAsync([FromBody]AuthorPostDTO author)
{
    // Automatic validation of the AuthorDTO based on data annotations
    if (!ModelState.IsValid)
    {
        // Return a 400 Bad Request with the validation errors
        return BadRequest(ModelState);
    }

    try
    {
        Author response = await _authorLogic.PostAsync(author);

        return Created(nameof(Post), response);
    }
    catch (Exception)
    {
        return StatusCode(StatusCodes.Status500InternalServerError);
    }
}
```
This function gets the DataAnnotations to indicate this is a `POST` request. As well as annotations for the statuscodes it could return. This is for the Swagger documentation.