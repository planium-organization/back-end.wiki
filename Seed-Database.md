## Supervisor Id
```C#
Guid SupervisorIdTmp = Guid.Parse("bbbb1111-1111-1111-1111-111111111111");
```

## Student Id 
```C#
 Guid StudentIdTmp = Guid.Parse("bbbb2222-1111-1111-1111-111111111111");
```

## User (Supervisor and Student)
```C#
new ApplicationUser
                {
                    Id = SupervisorIdTmp,
                    UserName = "supervisor@gmail.com",
                    NormalizedUserName = "SUPERVISOR@GMAIL.COM",
                    Email = "supervisor@gmail.com",
                    NormalizedEmail = "SUPERVISOR@GMAIL.COM",
                    EmailConfirmed = true,
                    PasswordHash = hasher.HashPassword(null, "supervisor123"),
                    SecurityStamp = string.Empty
                },
                new ApplicationUser
                {
                    Id = StudentIdTmp,
                    UserName = "student@gmail.com",
                    NormalizedUserName = "STUDENT@GMAIL.COM",
                    Email = "student@gmail.com",
                    NormalizedEmail = "STUDENT@GMAIL.COM",
                    EmailConfirmed = true,
                    PasswordHash = hasher.HashPassword(null, "student123"),
                    SecurityStamp = string.Empty
                }
```

## Card
```C#
new Card
                {
                    CourseId = Guid.Parse("eeee1111-1111-1111-1111-111111111112"),
                    Description = "supervisor 1",
                    Id = Guid.Parse("cccc1111-1111-1111-1111-111111111111"),
                    DueDate = DateTime.Parse("2018-11-11"),
                    Duration   =  new TimeSpan(1,11,11),
                    StartTime = null,
                    Status = CardStatus.Todo,
                    StudentId = Guid.Parse("bbbb2222-1111-1111-1111-111111111111"),
                    SupervisorId = Guid.Parse("bbbb1111-1111-1111-1111-111111111111")
                }, new Card
                {
                    CourseId = Guid.Parse("eeee1111-1111-1111-1111-111111111111"),
                    Description = "supervisor 2",
                    Id = Guid.Parse("cccc1111-1111-1111-1111-111111111112"),
                    DueDate = DateTime.Parse("2019-11-12"),
                    Duration   =  new TimeSpan(2,11,11),
                    StartTime = null,
                    Status = CardStatus.Done,
                    StudentId = Guid.Parse("bbbb2222-1111-1111-1111-111111111111"),
                    SupervisorId = Guid.Parse("bbbb1111-1111-1111-1111-111111111111")
                }, new Card
                {
                    CourseId = Guid.Parse("eeee1111-1111-1111-1111-111111111112"),
                    Description = "student 1",
                    Id = Guid.Parse("cccc1111-1111-1111-1111-111111111113"),
                    DueDate = DateTime.Parse("2018-11-13"),
                    Duration   =  new TimeSpan(1,11,11),
                    StartTime = null,
                    Status = CardStatus.Todo,
                    StudentId = Guid.Parse("bbbb2222-1111-1111-1111-111111111111")
                }, new Card
                {
                    CourseId = Guid.Parse("eeee1111-1111-1111-1111-111111111111"),
                    Description = "student 2",
                    Id = Guid.Parse("cccc1111-1111-1111-1111-111111111114"),
                    DueDate = DateTime.Parse("2019-11-14"),
                    Duration   =  new TimeSpan(1,11,11),
                    StartTime = null,
                    Status = CardStatus.Todo,
                    StudentId = Guid.Parse("bbbb2222-1111-1111-1111-111111111111")
                }
‍‍‍‍‍```

## Comment
```C#
new Comment
                {
                    Id = Guid.Parse("dddd1111-1111-1111-1111-111111111111"),
                    Date = DateTime.Parse("2019-11-11"),
                    CreationTime = DateTime.Parse("2019-11-10T11:11:11"),
                    SupervisorId = Guid.Parse("bbbb1111-1111-1111-1111-111111111111"),
                    Text = "comment text 1",
                    StudentId = Guid.Parse("bbbb2222-1111-1111-1111-111111111111")
                }, new Comment
                {
                    Id = Guid.Parse("dddd1111-1111-1111-1111-111111111112"),
                    Date = DateTime.Parse("2019-11-11"),
                    CreationTime = DateTime.Parse("2019-11-12T11:11:11"),
                    SupervisorId = Guid.Parse("bbbb1111-1111-1111-1111-111111111111"),
                    Text = "comment text 2",
                    StudentId = Guid.Parse("bbbb2222-1111-1111-1111-111111111111")
                }
```