# Creating a new Workbook or Theme
## Overview

This page covers:
- Creating a new Workbook
- Creating a new Theme
- Adding custom behaviours to a Theme

## Creating a Workbook
Creating and initializing a new workbook is simple.

Simply select: 
>Create Files --> Create New Workbook

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/LOADW.png)

Enter the name the name of the workbook you'd like to create and hit:
>Create Workbook

You have now created and initialized a new Workbook within the Workbooks Directory.

## Creating a Theme
Themes in the TIE Suite are text files used to generate a button layout used for the TIE Coder.

The TIE Suite comes with a built in function to simplify creating custom themes from a pre-built Master List. 

Simply select:
>Create Files --> Create New Theme

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/LOADT1.PNG)

A new window will pop up showing **all** the behaviours included in the master list. To reference what behaviour corresponds to a given ID, please refer to the Theme Master List at:
>Resources --> Theme-Master-List-1.2-Backup.txt

**Do Not Open or Modify the Theme-Master-List.txt File in ANY way**

To include a behaviour in your custom Theme, simply click the button pertaining to said behaviour. Then, give your custom Theme a name. 

For example, assuming we want to include behaviours 1.2, 1.7 and M17 in our custom Theme, which we've called "T-Rex:

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/LOADT2.PNG)

Hit Finish.

You have now created a custom Theme within the Themes Directory.

## Adding Custom Behaviours
Since Themes are text files, the easiest way to add a custom behaviour (should you ever need to) is to go to your new custom Theme. We'll use T-Rex as an example. 

Navigate to the file:
>Themes --> T-Rex.txt

Open the File:

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/ADDT1.PNG)

To add a new custom behaviour, we're going to need 4 things:

1. A reference number: This is used by the Software to Display the Buttons in the correct order. 
2. An ID: This is Displayed on the Button to Identify it
3. A behaviour name: A Behaviour name that will be written to the Workbook whenever this button is used.(**This CANNOT contain commas. ie. ,**) 
4. A Button Type: Currently this is always 2. 

So, let's say we want to add short arm syndrome to T-Rex. We'll use the following components to describe it:

1. 25 (Start at 25 and increment by 1 for each subsequent custom behaviour if you must)
2. SAS
3. Short Arm Syndrome
4. 2

Now, to write this into our theme, we will write it as:

25,SAS,Short Arm Syndrome,2

We will simply add this to the next line in our text file:

![](https://github.com/CoreyMP/TIESuiteAux/blob/master/Images/ADDT2.PNG)

Save your file. 

When you next load this theme into the Suite, it will contain our new custom Behaviour. 


