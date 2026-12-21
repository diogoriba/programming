<link rel="stylesheet" href="style.css">

# Calling a Function

C# and .NET (the framework it comes with) have a bunch of functions already built in that we can use to do all sorts of stuff. Reading user keyboard input, writing to screen, opening/reading/writing to files, starting other applications, all sorts of stuff.

Let's use some functions to write text to screen and read user input so that we can start making our program a little more interactive. Type this down **manually** in the area between the {} highlighted in [the setup guide](1-setup.md).

It's important that you type it manually while studying, as things will happen as you do it in Visual Studio.

```cs
System.Console.WriteLine("hello world");
```

## Autocomplete

As you type, Visual Studio will show you a LOT of options whenever you get to the `.` or `(` parts.

![Autocomplete window](images/functions/autocomplete.png)

This is here to help you find what you're looking for. You can either press ESC to dismiss it or use arrow keys to navigate the list. It sometimes will also give you information about what a function does and what it expects as parameters.

![Autocomplete for functions](images/functions/autocomplete2.png)

## Running our new code

Now we're going to press F5 again to see what changed in our program:

![Running the code you changed](images/functions/runninghelloworld.png)

Yay! It showed the <span class="string">"hello world"</span> text on screen!! You can change that text as much as you want and press F5 to see different results when you run it.

## The structure of a function call

```cs
System.Console.WriteLine("hello world");
```

Let's break it down all the parts of this instruction.
1) **System**: this is a Namespace. C# groups things by namespace so that they're easier to find. The System namespace contains the function we're going to use.
2) **Console**: the name of the Class that has the function we're going to use. This is another way of grouping up things. Console has all sorts of functions that lets you interact with the black-and-white terminal console that opens when you run your program.
3) **WriteLine**: the Function that effectively writes a line of text to screen. When you open parenthesis after a function, that means you decided to call it and it will execute whatever code is in it (which, in this case, writes text to screen). The process of running this whatever code and deciding what it gives us back is called **evaluation**. Everything inside the parenthesis are called the **parameters** of a function.
4) **"hello world"**: text or a **string** of characters can be represented in code by putting it between " quotes. This is the parameter of the WriteLine function, and it is THE THING IT WILL WRITE ON SCREEN.
5) **;** ends the instruction to execute this function. With few exceptions, instructions end with a semicolon in C# as a convention. This exists to eliminate ambiguity only, but it's still required and your program will not run if you forget it.

The dots separating those parts are an operator to access things inside other things. So `System.` is accessing stuff contained inside the System namespace, `Console.` is accessing stuff contained inside the Console class, and this way we can get down to the `WriteLine` function which is what we want to call.

## Reading user input

We're going to use a different function call to read user input. So same as before make a new line in the area between the curly brackets that we've been using and type this manually:

```cs
System.Console.ReadLine();
```

When the autocomplete pops up, you'll see that it indicates that this function takes no parameters (the parenthesis after it are empty) and it has this **string** before it's definition. This means that when this function gets called and **evaluates**, it gives us back a string of characters which is whatever the user typed in.

![Autocomplete for the ReadLine function](images/functions/autocomplete3.png)

Since this function **evaluates** to a string of characters, imagine as if the entire function call will be replaced by whatever the user types in.

|function call|becomes|
|-------|------------|
| `System.Console.ReadLine()` | `"whatever i type"` |

That is a **string** of characters, which is something that we could use as the parameter for the `System.Console.WriteLine` function and write it to the screen.

Our code becomes:

```cs
System.Console.WriteLine(System.Console.ReadLine());
```

This is the same structure as before, but we're using a function call to read input, which evaluates to a string of characters (1), which is used as the parameter for another function call which writes to screen (2):

![Nested function calls](images/functions/nestedfunctioncalls.png)

If you press F5 again, the program runs, waits for you to type in something, press enter, and then it shows whatever you typed again:

![Nested function execution](images/functions/runningnestedfunctions.png)

It works... but it is getting quite confusing. There must be a better way to do this.

[NEXT](3-variables.md)