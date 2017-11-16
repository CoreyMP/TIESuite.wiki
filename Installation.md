# Installation

For the moment, installing the TIE Suite is somewhat complicated. 

It is currently only tested on Windows 7 or newer. 

Installing the TIE Suite from scratch involves: 

 - Downloading the TIE Suite repository.
 - Installing python 2.7-64bit, VLC-64bit, pip and a package of python modules.

The entire process should take 10-15 minutes.  

## Windows 

### Step 1 - Getting the TIE Suite

To actually get a copy of the TIE Suite, go to the following URL: https://github.com/CoreyMP/TIESuite

Click Clone or Download, and select Download ZIP

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/REPD.PNG)

Extract the directory. Make note of the Resources directory, we'll need it for step 5. 

### Step 2 - Python 2.7 

Python 2.7 is the version currently used by the TIE Suite.

To download the installer for python 2.7 please visit: https://www.python.org/download/releases/2.7/

Select the 64-Bit Installer. 

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WP27D.PNG)

Proceed to install Python as normal. 

### Step 3 - VLC 2.2.6

VLC 2.2.6 is the version currently used by the TIE Suite. 

To Download the installer for VLC 2.2.6 please visit: https://www.videolan.org/vlc/download-windows.html

Click the drop down button, then select the 64-Bit Installer.

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WVLC226D.PNG)

Proceed to install VLC as normal. 

### Step 4 - Installing pip

The last part of the installation involves installing modules for the software to use. 

The easiest way to do this is to use pip, but first we'll need to install that.

Navigate to your python directory. By default, this should be: C:\Python27

If you can't find it, perform a search for python.exe on your computer; the folder should look like this:

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WPIPD1.PNG)

From here, we're going to open a windows command line. If you're not familiar with Bash, that's fine, I'll walk you through the instructions (you'll feel like a hacker by the end, I promise). 

To open the command line type "cmd" into the file explorer in the C:\Python27 folder.

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WPIPD2.PNG)

To install pip, type the following into the command line: 
>python get-pip.py

After a few seconds pip should be installed. Please note in the image here, I already have pip installed, so your output will be different. 

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WPIPD3.PNG)

Pip should now be installed. 

**Keep the command line open.** 

### Step 5 - Installing Python Modules

Now we need to install the modules. 

**From the Resources directory contained in the TIESuite repository, copy and paste the _requirements.txt_ file into the following directory: C:\Python27\Scripts** 

You can copy that into the file explorer, or easily navigate there by hand:

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WMODD1.PNG)

Now we'll move our command line into the scripts directory as well. 

Type the following into the command line: 
>cd Scripts

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WMODD2.png)

Your command line is now in the scripts directory. From here we'll use pip to install the modules we need. 

Type the following into the command line: 
>pip install -r requirements.txt

After a minute or 2, all the modules should be installed. Please note in the image here, I already have the modules installed, so your output will be different. 

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/WMODD3.PNG)

The modules should now be installed.

### Step 6 - Running the TIE Suite

Finally it's time to use the software. 

To run the TIE Suite, double click the TIE-Suite.py file. 

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/TIN6.PNG)

