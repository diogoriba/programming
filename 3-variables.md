<link rel="stylesheet" href="style.css">

# Variables

[In the previous section](2-functions.md#reading-user-input) we had a function that read user input and evaluated to a string of characters.

Instead of nesting that function inside the exeuction of another function, there's a better way to do it: we can assign it to a variable. A variable lets you give a value a name, and whenever that variable is **evaluated**, it gives you whatever value is stored in it.

## Declaration

To use a variable you must first declare it:

```cs
string myVariable;
```

* **string**: this is the TYPE of the variable you are declaring.
* **myVariable**: this is the NAME of the variable, and the name is the thing that when we use it in other places in our code, it will be **evaluated** to the content of that variable.

The type of the variable could be many things. The most common built-in variable types you're going to use:

1) **string** for text
2) **int** for integer numbers
3) **float** for decimals and numbers with fractionary values (3.14)
4) **bool** for boolean values that can only be either `true` or `false`

The name of the variable can be anything, but it can't start with a number or symbol (with few exceptions like _). The most popular convention for C# is to use camelCase for variables and CapitalWords for functions and classes (don't worry about classes yet lol).

At this moment, the variable is declared and is ready to be used, but it has no value assigned to it yet.

## Attribution

Now in a new line we give it a value:

```cs
myVariable = "hello world";
```

At this point the variable called `myVariable` does have content in it, and it will evaluate to <span class="string">"hello world"</span> whenever it gets evaluated. So that means that instead of the actual text, we could call `System.Console.WriteLine` passing this variable as the parameter:

```cs
string myVariable;
myVariable = "hello world";
System.Console.WriteLine(myVariable);
```

![Declaration and Assignment](images/variables/declarationandassignment.png)

If you run your program with F5 now, you will see `hello world` printed on screen.

Now here's the catch: we can assign the value of that variable to whatever we want that has that data type. Including function calls. So we can change our example so that the value of myVariable gets assigned to the result of the evaluation of the `System.Console.ReadLine` function. Since this function **evaluates** to a **string**, which is the same type as our variable, the attribution works:

```cs
string myVariable;
myVariable = System.Console.ReadLine();
System.Console.WriteLine(myVariable);
```

If you run your program now, it will now read whatever you type in, press enter, and then it will print the text you typed back to you. But now the code itself is cleaner and easier to follow.

## Value manipulation

We can attribute value to a variable multiple times and manipulate its value. So we could change our program to read whatever the user typed, assign it to a variable, and then change the value stored in the variable so that we add "!!!" to the end of it:

```cs
string myVariable;
myVariable = System.Console.ReadLine();
myVariable = myVariable + "!!!";
System.Console.WriteLine(myVariable);
```

The line we added is doing attribution again. It will first evaluate the entire part that is on the right side of the equals sign `myVariable + "!!!"`. In sequence what will happen is that it will evaluate `myVariable` to whatever is stored in that variable (<span class="string">"whatever i type"</span>) and then add "!!!" to the end of it, resulting in <span class="string">"whatever i type!!!"</span>.

Let's try running it now:

![Running the example with variable manipulation](images/variables/runningvaluemanipulation.png)

## Declaration and attribution in the same line

It's possible to declare AND attribute a value to a variable at the same time. You'll see people do this many times not to spend too many lines setting up variables:

```cs
string myVariable = System.Console.ReadLine() + "!!!";
System.Console.WriteLine(myVariable);
```

Is the same thing that we did before, but uses fewer lines to set up the value of our `myVariable`.

## Challenge

Use what you learned and the System.Console.ReadLine, System.Console.Write, System.Console.WriteLine functions to edit your program so that it shows:

```
What is your name? _
```

You would type your name in the same line as the question. And after you finish typing your name and press enter, it would print:

```
What is your name? John
Hi John!!!
```
