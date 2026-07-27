# Coding Standards

* Meaningful comments - why something is there, explain functions at the top instead of commenting after every line.
* Keep code as tidy as possible, get rid of unnecessary indents, empty methods, comments. Keep things condensed.
* CamelCase and Pascal for Naming conventions.
* Be consistent - mainly use the stuff we learn in class.
* indentation and spacing, indent by 1 tab.
* Use explicit variable types (**no var**, use string, bool, int, etc)
* Be clear with your documenting, commit messages, comments, etc. You should be able to know the purpose of something at face value.

***

# Identifier Names (Methods, Variables etc.)

**Identifiers MUST start with a letter or underscore**

**Identifiers should NOT match the C# keywords** (if avoidable), for instance don't create a variable called `using` even if prefixed with '@' like `@using`,
it's valid code but annoying to work with and can break if you're not careful.

***

https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names