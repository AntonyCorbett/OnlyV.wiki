This page provides brief instructions on using the OnlyV Bible text image software. It runs on Windows 10 and requires .NET framework 4.7

# Installation

Download and run the [OnlyVSetup.exe](https://github.com/AntonyCorbett/OnlyV/releases/latest) file. OnlyV doesn't install system DLLs, register files or otherwise mess with your system. When installation is complete, run OnlyV from the desktop shortcut or Windows Start menu.

# Configuration

## In Brief

When you run OnlyV for the first time, you will be prompted to download a Bible epub file from jw.org and drag and drop it onto the application window. You should be able to use most languages and either the old or new edition.

## In Detail

This section describes each of the settings in detail. Note that I try to keep the documentation up-to-date and it may at times refer to functions or settings that are only available in a pre-release version of the software.

**Display => Media Monitor** - OnlyV lists all of the display devices attached to your PC. Select the one you want to display the images on.

**Display => JW Library compatibility mode** - If checked, OnlyV will attempt to cooperate with the JW Library app (and JW Library Sign Language app) over use of the media display. If you use this mode it's recommended that you have a plain black Windows desktop on the media monitor.

**Miscellaneous => Main window always on top** - If checked, the OnlyV window remains on top of others. Note that OnlyV automatically remains on top when media is being displayed.

**Miscellaneous => Logging Level** - This refers to the level of detail that is recorded in the OnlyV log files. The levels appear in order of descending verbosity. The default value is "Information". It's important that you DO NOT set the level to Debug or Verbose unless investigating a problem. The log files are stored in "Documents\OnlyV\Logs".

## Command-Line Options

You can specify the "/id=" command-line option to include a unique identifier when storing settings. For example, if you append "/id=Warwick" (without the quotation marks) to the target of an OnlyV desktop shortcut and then launch the program, your settings will be specific to the "Warwick" shortcut.

The "--nogpu" switch can be specified if you want to disable all hardware graphics acceleration for the OnlyV application. This should only be used if the main window does not render properly (very occasionally a graphics device driver is incompatible with Microsoft WPF applications).

The "--nosettings" switch can be specified if you want to hide the "Settings" button

# Log

OnlyV maintains a log (a simple text file) of activity which can be useful if you run into problems. The log is stored in the "Documents\OnlyV\Logs" folder.