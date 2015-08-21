C# is one of the easiest and most useful programming languages of all time. Here will be some explanations on how to code basic things C#.

### Claiming a New Function
#### This function that we made is called NewFunction.
```sh
private void NewFunction()
{
    
}
```

### Adding Code to a Function
#### This function turns the label named "SkillText" to the color red.
```sh
private void NewFunction()
{
    SkillText.ForeColor = Color.Red;
}
```

### Including If Statements With Functions
#### We made a new function and added a if statement to it. If the button named "BigButton" is clicked, then the function NewFunction() would happen, which turns the label named "SkillText" to the color red.
```sh
private void CheckColor()
{
    if (BigButton.Clicked == true)
    {
         NewFunction();
    }
}