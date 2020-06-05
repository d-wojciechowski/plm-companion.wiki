# About server addon

Server addon is a native application written in GoLang. It is directly compiled to byte code which is executed on the remote server to which plugin will be connected to. 

## Supported systems

Currently, we are supporting the following systems:
1. Windows x64
1. Linux x64
1. Linux x86
1. MacOS x64

## How to get it

There are two options to get compiled files to easily run addon:
1. GitHub package page on addon repository : [Link](https://github.com/d-wojciechowski/plm-companion-addon/releases)
2. My personal server, where you can find all necessary files: [Link](https://dwojciechowski.com/explore/plmCompanion/LATEST/addon)

If you are familiar with GoLang, you can compile it on your own, clone [Repository](https://github.com/d-wojciechowski/plm-companion-addon), and run make file to compile it in one command.

## How To run

It is a standard executable file, which is running like any other application. You can run it in the background. Or configure it to run as a autostart.

### Important!

The app is run with PATH which is available in the command line you are using.