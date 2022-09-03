# Adding Attachments

To add new attachments on your firearm it is simple.

<br     />

###### [] Introduction

The "Attachments List" prefab gives the categories of the attachments.
Which are...

```
() Barrels = barrelattachments
() Optics = opticsattachments
() Stocks = stocksattachments
() Body Attachments = bodyattachments
() Skins = skins
() Ammo Types = ammotypes
() Magazine Types = magtypes
() Firearm Mechanisms = firearmmechanisms
() Underbarrels = underbarrels
```

<br      />

###### [] Heads Up

Make sure you've already set up your defaults. It was said in "Getting Started" guide.
If you do, you are ready for adding attachments on your gun.

<br     />

###### [] Step 1: Adding Attachments On The Desired Container

Get to the prefab that you want to add your attachment on. (Here I'll be adding a stock, so I'll go to the "stocksattachments" prefab)

<br    />

![baseprefab](https://github.com/lowqualitysoarin/Pravus-Framework-Tools/blob/main/Pravus-Weapon-Support-101/Guide-Images/stockmenu1.png?raw=true)

First we'll be adding names.
Hit the "+" icon to add a new string.

<br     />

![baseprefab](https://github.com/lowqualitysoarin/Pravus-Framework-Tools/blob/main/Pravus-Weapon-Support-101/Guide-Images/addandremove.png?raw=true)

After that. Change the numerical number in the end of the id.
> The system uses arrays, soo it needs to be in order. Like you'll have to do. "x_attachment0, x_attachment1, x_attachment2, and so on, depending on how many attachments are you going to add..."

<br      />

![baseprefab](https://github.com/lowqualitysoarin/Pravus-Framework-Tools/blob/main/Pravus-Weapon-Support-101/Guide-Images/stocknames.png?raw=true)

You can also rename the default/very first attachment slot.

<br      />

Then we'll give the attachments objects now.

<br      />

![image](https://user-images.githubusercontent.com/112636231/188277145-ea09f370-9119-4769-9ca0-bc5bd6b4b991.png)

You can set the default attachment into any objects you want. For example if your stock has a default variant, you might want to replace the item in the first attachment slot as that game object.

After that.. Add a new item in "Game Objects" category. And change the numerical number in the end of the id like the same thing you did with the name. Then add a game object in the the new container and done!

<br     />

![baseprefab](https://github.com/lowqualitysoarin/Pravus-Framework-Tools/blob/main/Pravus-Weapon-Support-101/Guide-Images/stockobjects.png?raw=true)

Other attachments categories uses the same thing. You did here, and it should be all easy for you.

<br     />

###### [] Heads Up #2

The first item on some categories are automatically set as default. And can trigger some functions that restores defaults, etc...
> For Example: Barrels, Stocks, Magazines, Underbarrels.

If you have nothing to add in your Attachment's gameObject use the "empty (DO NOT REMOVE)" prefab.







