Once you have added the library via NuGet, there isn't much work to do.

First, you need to define the creator of the Menu. This is used on the closing screen on the menu. This __needs__ to be done before creating any menu.
```cs
Menu.SetCreator("MorningStar"); //Don't set it to MorningStar x)
```

Now, all you have to do is to create an instance of the class `Menu`.

```cs
Menu m = new Menu(new string[] {"CHoice 1", "Choice 2", "Choice 3"}, new Action[] {Method1, Method2, Method3});
```

There always needs to be as much method as there is choices. If not, the program will return an exception on the creation of the Menu.

The type `Action` represent a method that returns void and don't have any parameter.

Theses functions will be called when the user select the corresponding option inside the menu.


# Note
The key escape will always quit the program, no matter where you are in it. I will add an option to disable this later, but for now you have to live with that. 