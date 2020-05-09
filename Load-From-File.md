# Load From File
One of the most commonly used (and one of the most irritating) things while windchill configuration/customization is Load From File mechanism. It would be handy to be able to import files stored in the repository with one click, and here you have it!

## Prerequisites

You should have configured plugin (with addon), to see how to, please follow [Configuration](https://github.com/d-wojciechowski/plm-companion/wiki/Configuration) page.

## How to use it

![lff](https://dwojciechowski.pl/explore/plmCompanion/images/IMG_LFF_12.png)

You can select multiple folders/files which will be loaded, there is no restriction about an extension. So be careful, it is possible to launch LoadFromFile on .exe file.

![lff](https://dwojciechowski.pl/explore/plmCompanion/images/IMG_LFF_22.png)

This dialog is designed to mark files to be loaded via LoadFromFile. 

### Pre run configuration

This plugin will not copy files for you. If you want to have files copied to the specified location, you can choose the run configuration which will do that for you. A good option to accomplish that is to run an ANT script. But that is up to you, there was no point in implementing a copy mechanism because every Windchill project follows a different way of organizing files.

It is important to mention that LoadFromFile will be performed **AFTER** termination of selected run configuration. Termination means successfully finished action or manual kill of process.

Since there is a variety of possible types of run configurations, there is no way to define a single "fail-safe" mechanism. So if your configuration will fail, default to selected run configuration path will be done.

### Load File selection
From the initial pool of files, you can limit files to be loaded by select / unselect files from the list. Only **selected** files will be loaded.

## Component description

| **No.** | **Description** | **Example** |
| ------ | ------ | ------ |
| 1 | One of possible places to define WT_HOME | /app/test |
| 2 | Remote folder picker | |
| 3 | Available options on which level LoadFromFile will be executed | Org |
| 4 | Name of organization, enabled and used when the level is not Root | CUSTOMER ORG |
| 5 | Name of the container, enabled and used when the level is not Root nor Org | Common |
| 6 | Selected run configuration, by default, no run configuration selected | Do Nothing |
| 6 | List of all available run configurations defined in current project | Copy |
| 7 | List of files, which are in folder| |
