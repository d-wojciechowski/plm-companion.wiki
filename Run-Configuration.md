## Prerequisites

You should have configured plugin (with addon), to see how to, please follow [Configuration](https://github.com/d-wojciechowski/plm-companion/wiki/Configuration) page.

## Idea behind it

Thanks to your feedback, I realized that there is a need for something like RunConfiguration. Why? Because some of you use PLM Companion not only for work with Windchill PLM by PTC. With run configuration, you can chain multiple run configurations to do something more complex. And it would be good to give you the next option for executing windchill commands, now in more Intellij IDEA way.

## Interaction
![image](https://dwojciechowski.pl/explore/plmCompanion/images/RunConfig-1.png)

In the top right corner you can find Run/Debug configuration Combobox action, on click you will see either dropdown list with already specified run/debug configurations, or you will see edit run configuration dialog.

![image](https://dwojciechowski.pl/explore/plmCompanion/images/RunConfig-2.png)

In the opened dialog, when you click **+** you will see a list of run configuration templates. There is one called "Remote Command" with a plugin icon, select it.

![image](https://dwojciechowski.pl/explore/plmCompanion/images/RunConfig-3.png)

Above you can see example dialog when "Remote Command"  was chosen.

| **No** | **Description** |
| ------ | ------ |
| 1 | Currently viewed run configuration, it is a context of current window  |
| 2 | Name of the run configuration, specify whatever you want |
| 3 | Selected command to be run, it can be selected from the list below, or manually typed | 
| 4 | List of saved commands, that is the same list as in [Command Execution Section](https://github.com/d-wojciechowski/plm-companion/wiki/Command-Execution)| 
| 5 | You can add here another run/debug configurations to be executed before this one. It may be useful to make more complex run scenarios. Remote Command can be also referenced in other run configurations to be executed before them. | 
| 6 | Usual OK/Cancel/Apply section, nothing fancy. | 

![image](https://dwojciechowski.pl/explore/plmCompanion/images/RunConfig-4.png)

After clicking OK or Apply new configuration is added and can be executed by the "Run" icon, next to it.

![image](https://dwojciechowski.pl/explore/plmCompanion/images/RunConfig-5.png)

Automatically after run click, the Command tab is focused. And the output from the command will be visible.
