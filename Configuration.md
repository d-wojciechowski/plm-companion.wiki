## Prerequisites 
1.  Plugin Installed
1.  Addon running on remote server (or locally)
1.  Open port 4040 on remote server (or locally)
1.  The hostname is valid and may be reached from the local machine.

## Configuration

1.  On right side, you may find the tab with name "**Windchill**" and **yellow** icon. Click on it.
1.  Now, you should be able to see following panel:

![pluginPane](https://dwojciechowski.pl/explore/plmCompanion/images/IMG1.png)

3.  This panel contains a button which in this example has a name **"Scanning Stopped"**, on click action will be performed which will enable scanning. And this button label and icon will be changing according to the site state.

4.  Click on Configure. You should be able to see windows similar to this:
![configurationPane](https://dwojciechowski.pl/explore/plmCompanion/images/IMG2.png)

| **No.** | **Description** | **Example** |
| ------ | ------ | ------ |
| 1| Protocol on which site scanning will be performed | http / https |
| 2| Valid hostname on which site is available from the system where IDE is | google.com |
| 3| Port number where service is exposed | 80 |
| 4| If the site supports basic auth, login of user | exampleLogin |
| 5| If the site supports basic auth, password of user | secretPassword |
| 6| Refresh rate which defines how often check if the site is up will be performed | 1000 |
| 7| Some remote actions may take a while to perform, or connection is very poor, and after that time timeout will be thrown | 5000 |
| 8| That string will be appended to hostname to ping site under subpath | /Example/test |
| 9| Path where Windchill logs are stored | /app/test/logs |
| 10| If the connection between plugin and addon is established, the button will open a window with remote file explorer | Button |

5.  On **OK** settings will be saved, and the plugin will be able to connect to remote server.