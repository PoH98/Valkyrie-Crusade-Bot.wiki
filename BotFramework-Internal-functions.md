# Emulator controlling commands
So here are some functions that had been included for controlling the emulator. It uses Adb and minitouch for all actions so it works in background even if your emulator is minimized or you opened other programs. It will extract all adb and minitouch files if it doesn't found it too!

> As you remember installation, there will be haven't started any process yet, this have to be handled by you as sometimes you might want the script to close emulators or some disconnection. However don't be scared, I had prepaired all the functions!

## Emulator Starting & Connecting
> public variables
* `Variables.Proc`(Process) - The emulator process, do not attach other processes into this!! Set it to null everytime you closes the emulator and the script will detected closed emulator
* `Variables.Controlled_Device`(Object) - The android system that is connected with the framework
> public functions
* `BotCore.StartEmulator()` - Start Emulator which is already loaded in Variables.EmulatorPath()
* `BotCore.ConnectAndroidEmulator()` - Connect the started emulator and minitouch and Adb and etc.... make sure you started the emulator first before connect
* `BotCore.ResizeEmulator()` - resize the emulator according to Variables.EmulatorHeight, EmulatorsWidth and EmulatorsDpi
* 'BotCore.RestartEmulator()` - restart emulator
* `BotCore.CloseEmulator()` - close the emulator

## Emulator Touching
* `BotCore.SendTap(int x, int y)` or `BotCore.SendTap(Point point)` - Send a tap to location!
* `BotCore.SendSwipe(int startX, int startY, int endX, int endY, int usedTime)` or `BotCore.SendSwipe(Point start, Point end, int usedTime)` - Send swipe from start point to end point with usetime in miliseconds
* `BotCore.Minitouch(string command)` - See minitouch on their commands. Use this to performs two or more alien fingers click at same time!
* `BotCore.SendText(string text)` - Send words to emulator for simulating typing
* `BotCore.Delay(int miliseconds)`(not recommand as fixed delay can be caught easily and get banned) or `BotCore.Delay(int mintime, int maxtime)` or `BotCore.Delay(int randomtime, bool accurate)` or `BotCore.Delay(TimeSpan time)` - create delays between click or other operations with random or accurate delay

## Image Detection
> Will continue next time I am free