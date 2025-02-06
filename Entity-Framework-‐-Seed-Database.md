In order to seed data to the database, coverride the `OnModelCreating` method in your `DbContext` class and instruct the entity it should contain the provided data.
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