# Logs
Here will be 3 logs settings for the framework.
## Prepration
* `Debug_.PrepairLog(bool encrypt)` will create the log file and delete old logs. Encrypt boolean is check if you want ecrypt the log or not for user readable or not.
* `Variables.richtextbox` set it with the richtextbox on the UI for showing logs when runtime
## Runtime
* `Variables.ScriptLog(string log, Color color)` will write the log as script log, which will shows on the UI with the color setup. Color can be ignored if you just want a black color log.
* `Variables.AdvanceLog(string log)` write the log as advanced version, which is normally not shown in UI, but written into the file. Use this for extra logs which is not for normal users, but still can be shown when `Variables.AdvanceLogShow = true` with red color log on `Variables.richtextbox`
* `Debug_.WriteLine(string log)` write the log to file directly, almost same as AdvanceLog but this one will confirm no shown on UI
