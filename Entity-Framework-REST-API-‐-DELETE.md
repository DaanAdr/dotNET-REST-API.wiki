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

Then create a function that will post the data to the database.
```C#
public async Task<bool> DeleteAuthor(Guid id)
{
    Author? author = await GetAuthorById(id);

    if (author != null) 
    {
        _dbContext.Author.Remove(author);
        await _dbContext.SaveChangesAsync();

        return true;
    }

    throw new KeyNotFoundException($"Author with ID {id} not found.");
}
```
Notice that this function gets the full object, as the delete function that that instead of only the ID.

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
public async Task<bool> DeleteAuthor(string id)
{
    try
    {
        return await _dbLogic.DeleteAuthor(Guid.Parse(id));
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

Then create a function that will serve as the endpoint for the `DELETE` request.
```C#
[HttpDelete("{id}")]
[ProducesResponseType(typeof(Author), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(string), StatusCodes.Status400BadRequest)]
[ProducesResponseType(typeof(string), StatusCodes.Status404NotFound)]
[ProducesResponseType(typeof(string), StatusCodes.Status500InternalServerError)]
public async Task<IActionResult> Delete(string id)
{
    try
    {
        await _authorLogic.DeleteAuthor(id);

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
```
This function gets the DataAnnotations to indicate this is a `DELETE` request. As well as annotations for the statuscodes it could return. This is for the Swagger documentation.