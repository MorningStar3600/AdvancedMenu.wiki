Looking to access to the mouse position, or pressed buttons? You are at the right place.
This subject is a bit more advanced, therefore continue at your own risks.

First things first, mouse handling only work on a dedicated, separated windows. It does __not__ work for execution in IDE. For instance, Jetbrains Rider launch apps inside the IDE... The library will just ignore mouse event in that case.

# Custom actions
For now, mouse and keyboard handler are **only** accessible through a menu. You need to create a menu, and call the function 
```CS
EventHandler.WaitForCustomAction();
```
This will tell the system to listen to events (mouse and keyboard). 
Then, you need to register theses events. 

## Keyboard
```cs
static void CustomEventHandler()
{
    EventHandler.WaitForCustomAction();
    
    EventHandler.AddKeyboardHandler(KeyboardHandler);
}

static void KeyboardHandler(char c, int i)
{
    Console.Write(c);
}
```
Be aware, the function addKeyboardHandler will only accept functions that return void with a char and an int in parameters. 
Each time a key is pressed, every registered functions will be called.

Functionality such as key pressed/key released will come in later release (for more advanced stuffs).

You can call at any time the function `RemoveKeyboadHandler` to remove an event handler.
```cs
EventHandle.RemoveKeyboadHandler(yourMethod);
```

PS: the 'i' correspond to the virtual key associated to the pressed key, more on that [here](https://learn.microsoft.com/en-us/dotnet/api/system.consolekey?view=net-7.0&redirectedfrom=MSDN)

## Mouse
As for the keyboard, you can call the function `AddMouseHandler`
```cs
static void CustomEventHandler()
{
    EventHandler.WaitForCustomAction();
    EventHandler.AddMouseHandler(MouseHandler);
}

static void MouseHandler(int x, int y, int mouseButton, int mouseButtonState)
{
    if (mouseButton == 0 && mouseButtonState == 1) Console.SetCursorPosition(x,y);
}
```

And remove any via `EventHandler.RemoveMouseHandler`.

`mouseButton` and `mouseButtonState` are somehow not really... clear to understand. Try it out, and find how it work yourself, i don't have (rn) a good way to explain it.

# Demo : Custom Mini Paint

```cs
using MenuSystem;
using EventHandler = MenuSystem.EventHandler;


public class Program
{
    private static char lastChar;
    public static void Main(string[] args)
    {
        Menu.SetCreator("AM");

        Menu mainMenu = new Menu(new[] { "Start CPaint"}, new[] {CustomEventHandler});

        lastChar = 'o';
    }

    static void CustomEventHandler()
    {
        EventHandler.WaitForCustomAction();
        EventHandler.AddKeyboardHandler(KeyboardHandler);
        EventHandler.AddMouseHandler(MouseHandler);
    }

    static void KeyboardHandler(char c, int i)
    {

        if (i == 13)
        {
            Console.Clear();
            return;
        }

        lastChar = c;
    }

    static void MouseHandler(int x, int y, int mouseButton, int mouseButtonState)
    {
        if (mouseButton == 1 && mouseButtonState == 1)
        {
            Console.SetCursorPosition(x,y);
            Console.Write(lastChar);
        }
    }
}
```
Just a small example to show the potential of these handlers. 
And I have quite a few idea for more advanced settings (including character size, fullscreen gestion and more !)