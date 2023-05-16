# SignIn
Form for user to SignIn and authorize

```Kotlin 
fun SignIn 
```

2 OutlinedTextField for eMail and Password
```Kotlin
OutlinedTextField()
```

Clickable text to navigate SignUp form
```Kotlin
Text(
    text = "Sign Up Now",
    color = MaterialTheme.colorScheme.onBackground,
    modifier = Modifier
        .clickable { navController.navigate(Destinations.SignUp) }
        .padding(top = 10.dp))
}
```

# SignUp
Form for user to create their account 
```Kotlin
fun SignUp
```

3 OutlinedTextField for Login, eMail and Password
Each input is connected with regex
```Kotlin
OutlinedTextField()
```

Error message label for user
```Kotlin
Text(text = errorMessage, color = MaterialTheme.colorScheme.error, modifier = Modifier.fillMaxWidth())
```

# Regex
Regex validation used in Sign Up form
## Login validation
min 4, max 40 characters leters and numbers
```Kotlin
fun isValidLogin(loginStr:String) =
    Pattern
        .compile(
            "[A-Za-z0-9]{4,40}$",
            Pattern.CASE_INSENSITIVE
        ).matcher(loginStr).find()
```

## Email validation
standard email regex
```Kotlin
fun isValidEmail(emailStr: String) =
    Pattern
        .compile(
            "^[A-Z0-9._%+-]+@[A-Z0-9.-]+\\.[A-Z]{2,6}$",
            Pattern.CASE_INSENSITIVE
        ).matcher(emailStr).find()
```

## Password validation 
min 4 characters (1 special character and 1 number)
```Kotlin
fun isValidPasswd(passwdStr:String) =
    Pattern
        .compile(
            "^(?=.*[0-9])(?=.*[a-z])(?=.*[A-Z])(?=.*[@#$%^&+=])(?=\\S+$).{4,}$",
            Pattern.CASE_INSENSITIVE
        ).matcher(passwdStr).find()
```
