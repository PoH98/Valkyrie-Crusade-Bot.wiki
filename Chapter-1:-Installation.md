## BotFramework.dll Installation
* Step 1: Start Visual Studio, Add reference to BotFramework.dll
* Step 2: Add `using BotFramework;` to your top of the code
* Step 3: Create new class, named it whatever with : ScriptInterface (Example: `public class VCBotScript : ScriptInterface`)
* Step 4: There will have error appears, right click and click quick actions, implement Interface
* Step 5: A function will be generated, write your script inside it
* Step 6: Back to your `main()` or something like Form Load, make sure the framework detected your scriptInterface and Emulators installed on PC, copy the code below!
***

`OCR.PrepairOcr();//Make Script able to read text, default english. for more info, watch wiki!!`

`Variables.EmulatorPath();//Let script load and get emulators on the PC`

`BotCore.ReadConfig();//Read previous settings stored on the Bot, if no saved settings, will create one default`

`Variables.EmulatorWidth = 1280;//Set Emulator's Width to run this script`

`Variables.EmulatorHeight = 720;//Set Emulator's Height to run this script`

`Variables.EmulatorDpi = 160;//Set Emulator's DPI to run this scipt`

`ScriptRun.RunScript(true, (new VCBotScript() as ScriptInterface));//Run the previous created class with ScriptInterface`

***

### To Stop the script

`ScriptRun.StopScript();`

## Create your own support to your own Emulator

* Add new project as dll extention (.NET Framework 4.6.2 or above)
* Add `using BotFramework;` at the top of document
* Add `: EmulatorInterface` to your class
* Implement interface and you will get a few functions, there will how the framework control your emulator!
* After compiled, place the dll to Emulators folder and start the bot, it will able to load your extension now if you contains the code `Variables.EmulatorPath();//Let script load and get emulators on the PC`