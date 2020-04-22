# Emulator controlling commands
So here are some functions that had been included for controlling the emulator. It uses Adb and minitouch for all actions so it works in background even if your emulator is minimized or you opened other programs. It will extract all adb and minitouch files if it doesn't found it too!

> As you remember installation, there will be haven't started any process yet, this have to be handled by you as sometimes you might want the script to close emulators or some disconnection. However don't be scared, I had prepaired all the functions!

## Emulator Starting & Connecting & Closing
* `BotCore.StartEmulator()` - Start Emulator which is already loaded in Variables.EmulatorPath()
* `BotCore.ConnectAndroidEmulator()` - Connect the started emulator and minitouch and Adb and etc.... make sure you started the emulator first before connect
* `BotCore.ResizeEmulator()` - resize the emulator according to Variables.EmulatorHeight, EmulatorsWidth and EmulatorsDpi
* `BotCore.RestartEmulator()` - restart emulator
* `BotCore.CloseEmulator()` - close the emulator
* `BotCore.EjectSocket()` - removes saved temp file's records on which socket is currently in use and set all sockets to null

## Emulator Touching
* `BotCore.SendTap(int x, int y)` or `BotCore.SendTap(Point point)` - Send a tap to location!
* `BotCore.SendSwipe(int startX, int startY, int endX, int endY, int usedTime)` or `BotCore.SendSwipe(Point start, Point end, int usedTime)` - Send swipe from start point to end point with usetime in miliseconds
* `BotCore.Minitouch(string command)` - See minitouch on their commands. Use this to performs two or more alien fingers click at same time!
* `BotCore.SendText(string text)` - Send words to emulator for simulating typing
* `BotCore.Delay(int miliseconds)`(not recommand as fixed delay can be caught easily and get banned) or `BotCore.Delay(int mintime, int maxtime)` or `BotCore.Delay(int randomtime, bool accurate)` or `BotCore.Delay(TimeSpan time)` - create delays between click or other operations with random or accurate delay

## Image Detection
* `Screenshot.ImageCapture()` - Screenshot current frame of emulator, return bytes array of image
> The image capture mostly will use Emulator's shared path for capturing and reading. Try use Variables.NeedPull to pull the screenshot to other places if developing emulator extension if the emulator doesn't support shared path!

> As newer version now supports WinAPI Capture, so you can active `Variables.ForceWinApiCapt` to force capturing using winApi, which is more faster but sometimes will get black images. Use `Variables.ImageDebug = true` to verify that. Cautious to disable this before release as it will keep storing screenshot images on the harddisk without deleting it!

> If not force WinAPI for capturing which means user can select which to use, use `Variables.WinApiCapt` to define it capturing using WinAPI or Adb

* `BotCore.FindImage(Bitmap bitmap, Bitmap find, bool Graystyle)` or `BotCore.FindImage(byte[] screencapture, string findPath, bool GrayStyle)` or `BotCore.FindImage(byte[] screencapture, byte[] image)` or `indImage(byte[] screencapture, Bitmap find, bool GrayStyle)` - Find template from original image. If found return point, else return null
> Graystyle is changing the image and template to black white gray, for faster detection. However will not work if image need to detect colors!
> findPath is the path of the template image
* `BotCore.CropImage(byte[] original, Point start, Point End)` - crop the image to smaller size to reduce find image time. Return image's bytes array too
* `BotCore.Compress(Bitmap image)` - convert image to byte array for processing
* `BotCore.Decompress(byte[] image)` - convert image byte array back to Bitmap
## Color detection
* `BotCore.RGBComparer(byte[] image, Point point, Color color, int tolerance)` or `BotCore.RGBComparer(byte[] image, Point point, int red, int green, int blue, int tolerance)` - Check point on image contains the color setted, with tolarance. Return true if color is correct
> tolerance here will be not same as normal 0.?, as example for explaining: R=100, G=100, B=100 with tolerance 10, which means the range will be R=90, G=90, B=90 to R=110, G=110, B=110. If totally accurate color just set it to 0
* `BotCore.RGBComparer(byte[] rawimage, Color color)` - get if color exist in image
* `BotCore.RGBComparer(byte[] rawimage, Color color, out Point? point)`  - get if color exist in image and return the position of the color and true, else return false and null
* `BotCore.RGBComparer(byte[] rawimage, Color color, Point start, Point end, out Point? point)` - get if color exist in the range of point start and point end, return true and point of position if color found, else return false and null
* `BotCore.GetPixel(Point position, byte[] rawimage)` - get color on position from image array
## Config functions
* `BotCore.ChangeConfig(string key, string value)` - change the settings in Variables.Configure, if not found will add automatically
* `BotCore.ReadConfig()` - read config from `"Profiles\\" + profilePath + "\\bot.ini"`
* `BotCore.SaveConfig()` - save config and overwrite previous `"Profiles\\" + profilePath + "\\bot.ini"`
## Others functions
* `BotCore.StartGame(Bitmap icon, byte[] img)` - find for the app icon in screenshot and click it. Not recommanded!
* `BotCore.StartGame(string packagename)` - start app with using app's package name. Recommand!
* `BotCore.GameIsForeground(string packagename)` - check if app with package name is on foreground, return true or false
* `BotCore.InstallApk(string path)` - install application into android, path will be the apk path from PC
* `BotCore.KillGame(string packagename)` - kill the app with package name
* `BotCore.Pull(string from, string to)` - Pull file from emulator to PC
* `BotCore.Push(string from, string to, int permission)` - Push file from PC to emulator
* `BotCore.RotateImage(Image image, float angle)` - rotate image with angle, return back image
* `BotCore.Zoomout()` - execute two fingers touch simulation to zoom out
* `BotCore.SendEvent(int keyevent)` - execute keyevent same as Adb's keycode to android