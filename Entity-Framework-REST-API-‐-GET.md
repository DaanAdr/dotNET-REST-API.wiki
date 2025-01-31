# Database logic
First create a new class that will hold your databaselogic, or use the one that already exists. Then have the constructor instantiate the global variable for the dbContext class you created during setup. This should look something like this:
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

Then create a function that will get the data from the database.
```C#
public async Task<List<Author>> GetAllAsync()
{
    return await _dbContext.Author.AsNoTracking().ToListAsync();
}
```
AsNoTracking makes this function a readonly function, making it more efficient

<br>

# Business logic
Next create a logic class, or use the one that already exists. This class will execute the database function, and morph the data should this be required. Similar to the databaselogic class, the constructor for this class should instantiate the databaselogic class as a global variable. This should look as follows:
```C#
public class AuthorLogic
{
    private readonly AuthorDatabaseLogic _dbLogic;

    public AuthorLogic(AuthorDatabaseLogic databaseLogic)
    {
        _dbLogic = databaseLogic;
    }
}
```

<br>

Then create a function that will execute the database function
```C#
public async Task<List<Author>> GetAuthors()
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
```
This calling function should contain a try-catch block. We want to capture exceptions here, as it allows us to log them. We don't want to do that in the controller, we want to seperate those responsibilities.

<br>

# Controller
Lastly we want to create a controller, that houses an endpoint for the query, or use an existing one. In this controller we once again have a constructor that instantiates a global variable. This time it instantiates the logic class. This should looke something like this:
```C#
[ApiController]
[Route("[controller]")]
public class AuthorController : Controller
{
    private readonly AuthorLogic _authorLogic;

    public AuthorController(AuthorLogic authorLogic)
    {
        _authorLogic = authorLogic;
    }
}
```
Furthermore, the controller is decorated with some DataAnnotations, to indicate that its a controller. This also automatically generates some API routes.

<br>

Then create a function that will serve as the endpoint for the `GET` request.
```C#
[HttpGet]
[ProducesResponseType(typeof(List<Author>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
public async Task<IActionResult> Get()
{
    try
    {
        List<Author> authors = await _authorLogic.GetAuthors();
        return Ok(authors);
    }
    catch (Exception)
    {
        return StatusCode(StatusCodes.Status500InternalServerError);
    }
}
```
This function gets the DataAnnotations to indicate this is a `GET` request. As well as annotations for the statuscodes it could return. This is for the Swagger documentation.