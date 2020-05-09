# ESO AddOn Dependency Analyser

## Latest Version

* BETA 1.4.2 - [Windows Download](https://github.com/fr33r4ng3r/esoAddonDeps/releases/download/1.4.2/esoAddonDeps-1.4.2.msi)

## Disclaimer

This is early beta software - things will break.  Unless you're choosing actions listed below it's read only, so it's safe to try.  Please feel to post any issues you find here, or message me on discord.

## Introduction

I wrote esoAddonDeps (ESO Addon Dependency Analyser) because I found it somewhat frustrating having updated my addons and discovering in game that I was now missing libraries.  This was supposed to just tell me what I was missing, but the more I dug into it the more I realized things needed fixing.  For example I discovered that I have 8 copies of 1 particular library nested within other addons - including a way out of date version.  This tool will help you discover which dependencies are missing, which are duplicated and which addons or libraries are most out of date.

This does not replace Minion, nor does it serve the same function.  This tool lets you view your addons for recency and clean up duplicates.  I use this as a companion to Minion.

## Overview

[![](images/overview.png)](images/overview.png)

## Getting started

Click the *Browse* button and choose the folder where your addons are located.  Then client the *Analyse* button.
[[images/start.png]]

## Features

### Please maximize the windows and resize the columns to suite your needs

[[images/drag_me.png]]

### Libraries Panel

[[images/libs_panel.png]]

Hovering over a library will show a larger list of the folder(s) in which it's located as a tooltip

[[images/tooltip.png]]

### Addons Panel

The list of addons shows the missing required and optional dependencies in red.

[[images/missing_libs.png]]

Selecting a Library in the libraries panel with highlight all the addons that use it in yellow in the addons panel

[[images/selected_row.png]]

### Looks forward and backwards in time

The current release is selected, but for curiosity, the previous (or next releases) can be chosen from the dropdown.

[[images/releases.png]]

## Actions

>>> (BETA WARNING!  USE THESE AT YOUR OWN RISK)

**PLEASE BE SURE TO BACKUP YOUR ADDONS FOLDER FIRST**

### Compress

If an addon that is installed as a stand-alone library is also embedded in several addons and the version all match then right clicking on the library name will give you the option to compress the library.  This removes all the embedded duplicates and leaves only the root stand-alone library.

[[images/compress_action.png]]

The following warning is displayed first.  Click OK to delete the embedded duplicate folders.

[[images/compress_warning.png]]

### Delete

If an addon is duplicated and embedded in another addon, but is a different version you have the option to delete the embedded addon.  Check your versions carefully, you'll want to keep the latest version.

[[images/delete_action.png]]

The following warning is displayed first.  Click OK to delete the selected embedded library.

[[images/delete_warning.png]]

## License

Copyright 2020 fr33r4ng3r

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
