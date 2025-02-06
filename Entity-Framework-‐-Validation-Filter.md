# DataAnnotation
Entity Framework is capable of automatically validating input. Take the POST endpoint below for example
```C#
public async Task<IActionResult> PostAsync([FromBody]AuthorPostDTO author)
```
It expects a AuthorPostDTO. If we then look at this DTO, we'll see how the DataAnnotations dictate the rules that the input needs to adhere to.
```C#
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

# Custom input validation filter
When leaving the validation of user input to Entity Framework. It will return a status code of 400 BadRequest, with the response object looking as follows.
```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Firstname": [
      "Firstname can only contain letters."
    ]
  },
  "traceId": "00-31f1aaa84ede151fb58cd1c0547f22ce-6b5376be5f85011f-00"
}
```
Most of that really isn't necessary, and in this instance it's better to return statuscode 422 Unprocessable Content. Furthermore, Entity Framework could change the response in the future and have it reveal information we don't want it revealing. That is why it's best practise to create our own validation behaviour.

<br>

This can be done by done by creating a class that inherits `IActionFilter`, and populating it with a response we do want. 
```C#
public class InputValidationFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.ModelState.IsValid)
        {
            List<string> errors = context.ModelState.Values.SelectMany(v => v.Errors)
                                   .Select(e => e.ErrorMessage)
                                   .ToList();

            context.Result = new UnprocessableEntityObjectResult(errors);
        }
    }
    public void OnActionExecuted(ActionExecutedContext context) { }
}
```
In this example, the error response will just be a flat list of error messages. And a 422 status code.

<br>

# Registering custom input filter
We then have to register this filter in the `Program.cs` class, so it can be injected. And disable Entity Framework's automatic error response behaviour. This can be done in the `Program.cs` file, by including the following two lines.
```C#
builder.Services.AddScoped<InputValidationFilter>();
builder.Services.Configure<ApiBehaviorOptions>(options => options.SuppressModelStateInvalidFilter = true);
```

# Instruct endpoints to use the filter
We also have to instruct the endpoint to use the custom filter. This can be done by including the following DataAnnotation.
```C#
[ServiceFilter(typeof(InputValidationFilter))]
```