## How to use

### Add Package
```
dotnet add package GravatarPK
```

### Code
```csharp

using GravatarPK;

public class MyClass
{
     public void MyMethod(string email)
     {
           var gravatar = email.ToGravatarPK();
     }
}
```