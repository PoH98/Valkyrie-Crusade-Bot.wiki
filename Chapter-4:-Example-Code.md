So, here is some example for using the **BotFramework**:

`public class Example:ScriptInterface`  
`{`  
   `public void ScriptInterface.Script()
   {`  
    `//Read Config`  
    `BotCore.ReadConfig();`  
    `//Start Emulator`  
    `BotCore.StartEmulator();`  
    `//Tap the point 100, 100 on screen of emulator`  
    `BotCore.SendTap(100,100);`  
    `//Show a log`  
    `Variables.AdvanceLog("Sended Tap on 100, 100");`  
  `}`  
`}`  
  
`public class Program`  
`{`  
  `public static void main()`  
  `{`  
    `ScriptRun.RunScript(false, (new Example() as ScriptInterface));`  
  `}`  
`}`  

