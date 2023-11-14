Sometime, it becomes handy to have menus inside other menus. Luckily, this library will give you some options.

## Environment

To have imbricated menus, we first need to create one.

```cs
class Program
{
    private static Menu m;

    static void Main(string[] args)
    {
        Menu.SetCreator("MorningStar");
        m = new Menu(new string[] {"Option 1", "Option 2"}, new Action[] {Method1, Method2});
    }

    static void Method1()
    {
        Console.WriteLine("Option without submenu !");
    }

    static void Method2()
    {
        
    }
}
```
Our menu have to options, with two associated methods. 

We would like to make "Option 2" open a submenu of our main one.
For this, we will create a menu, and add two dedicated parameters.
```cs
Menu sm = new Menu(new string[] {"Only option"}, new Action[] {Method2_1}, true, m);
```

The first parameter represent whether or not the menu should be immedialtely displayed on screen on creation.
And the second menu... is our parent menu !

With this, the submenu will create an option "back" on it's own.

The complete code : 
```cs
class Program
{
    private static Menu m;

    static void Main(string[] args)
    {
        Menu.SetCreator("MorningStar");
        m = new Menu(new string[] {"Option 1", "Option 2"}, new Action[] {Method1, Method2});
    }

    static void Method1()
    {
        Console.WriteLine("Option without submenu !");
    }

    static void Method2()
    {
        Menu sm = new Menu(new string[] {"Only option"}, new Action[] {Method2_1}, true, m);
    }

    static void Method2_1()
    {
        Console.WriteLine("The only option of the menu !");
    }
}
```