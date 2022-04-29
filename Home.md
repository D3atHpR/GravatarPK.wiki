## How to use

### Add Package
```
dotnet add package GracatarPK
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