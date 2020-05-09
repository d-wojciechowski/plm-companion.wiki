## Prerequisites

1. In the configuration login, password and hostname are fulfilled. 
1. The hostname is valid and known to the system where IDE is running.

## Idea behind it

During development, it is common to execute commands on the remote server very frequently. To avoid that, functionality which lets you execute those command directly from IDE was added. **Remember that commands are executed from the same terminal where the server addon is launched**.

## Interaction

There are multiple ways to execute commands. Use whatever is useful to you!

### Permament shortcuts

![image](https://dwojciechowski.pl/explore/plmCompanion/images/51.png)

The plugin supports four permanent shortcuts, they are mostly used the most, so they deserve a special place!

Those special shortcuts status (enabled/disabled) may be controlled with the availability of the system. To learn more, please see [Configuration](https://github.com/d-wojciechowski/plm-companion/wiki/Configuration)

| **Command name** | **Actual command** |
| ------ | ------ |
| Windchill Stop | windchill stop |
| Windchill Start | windchill start |
| Windchill Restart | windchill stop && windchill start |
| Xconf Reload | xconfmanager -p |

### Custom Command
![image](https://dwojciechowski.pl/explore/plmCompanion/images/52.png)

There is no way to foresee every possible command, so we prepared for you a mechanism that allows you to define your own command on demand!.

1.  Expandable command input. you may expand it via a click on the "**fullscreen**" icon in the input text field.
1.  With "**+**" button you can add command filled in input from point 1. It will be directly added there.
1.  If you do not want to save command for the future, you may just run what is inside command input. 
1.  Commands after saving them may have assigned names (described later). Those commands will be marked with blue **A**(Alias).
1.  If the command does not have an Alias, command directly will be shown, with green **C**(Command).

![image](https://dwojciechowski.pl/explore/plmCompanion/images/53.png)

On the right-click menu, on one of the elements in the list, there are 4 actions available:
1.  Run, adds a command to be executed right away. The same behavior may be achieved by double click on the entry.
1.  Edit will edit **COMMAND** of the selected list entry. If the entry has an alias, it will change command, not the alias.
1.  Delete will simply delete the entry from the list.
1.  Alias is a functionality, which allows users to have very long commands named, to make distinction easy. 

### Command Panel

To follow with the execution status of commands, the new panel on the bottom of IDE is added. It holds all command executions during the current session.

![image](https://dwojciechowski.pl/explore/plmCompanion/images/54.png)

On left there is a list of commands executed, in order from earliest to oldest, the list is refreshed automatically. On double click, you switch content in the log pane.

On the right-hand side, there is a log pane, which will hold selected command output. It is possible to switch between commands, without losing information. 

On right-click on an item, there is a context menu with two options,
1.  **Delete**, which stops and deletes selected command.
2.  **Stop**, just stop command from execution. On the backend, the command is killed, without waiting for the normal end. 

Icons description

| **Icon** | **Description** |
| ------ | ------ |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/55.png) | Clear content of log pane |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/56.png) | Disable auto scroll on new content |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/57.png) | Command is running  |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/58.png) | Command is finished with Error |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/59.png) | Command is executed sucessfully |