## Prerequisites

1. In the configuration login, password, hostname, and log file location are fulfilled.
1. The hostname is valid and known to the system where IDE is running.

## Idea behind it

If your application produces a lot of logs (it should!) you probably care about logs to be easily accessible. No additional software is needed. Logs are available in the bottom pane of IDE.

## Interaction
![image](https://dwojciechowski.pl/explore/plmCompanion/images/61.png)

On the bottom pane of IDE, you can find the tab named **Windchill Log Viewer**. On click new pane will appear.

### Predefined panes

There are two predefined tabs for log viewer, one for Windchill PLM Method Server and second for BMS.
Pane contains one large text area, which will be filled with contents of the file.

### Custom log files
![image](https://dwojciechowski.pl/explore/plmCompanion/images/62.png)

On top of the pane, when you click on the "**+**" button, a new popup will appear with text field and button. Text Field will contain path on the remote server which points to the log file to be tailed. The button will open the remote file picker, which will show the tree of files on the remote server.

| **Icon** | **Description** |
| ------ | ------ |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/63.png) | Start tailing of selected file |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/64.png) | Restart tailing of the selected file (in case of predefined, restart with latest log file) |
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/65.png) | Stop tailing of selected file | 
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/66.png) | Clear content of pane, file tailing will not be stopped | 
| ![image](https://dwojciechowski.pl/explore/plmCompanion/images/67.png) | If the custom file is selected, you can change target file for pane | 