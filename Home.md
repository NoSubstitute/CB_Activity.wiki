# Welcome to the CB_Activity wiki!

Here's the semi-automatic instruction.

The entire tool requires access to your superadmin/CB Admin account. Else nothing will work.

It's possible to just download and copy this Sheets template.

Do note that if you're in a country where comma (,) is used as a delimiter in Sheets formulas, you may have to replace all my semi-colons (;) as that's what's used in Sweden. Sorry.

[CB_Activity Sheets template](https://docs.google.com/spreadsheets/d/1-1WhWZ4YdziuJQ9p4kxQxNEGDRLmJp2_-2ebuzkVbOU/copy)

Then you need to activate a trigger in your script.
So open the **Script Editor** in the _Tools_ menu.
Go to _Edit_, _Current project's triggers_, and _Add Trigger_.

Choose function _listCrOS_, deployment _Head_, event source _Time-driven_, trigger type _Hour timer_, and interval _Every hour_. Also pick a notification setting, I suggest _Notify me daily_. Save.

I definitely recommend you read the contents of the script before running any functions. If for nothing else at least so you know it looks like it'll only do what I say.

**The scripts can't do anything at all until you authorise them.**

I've run the automatic export from a domain with 23 500 devices, without getting a time-out. It did take a while, but it kept going till it was done.

Now, this is not as fancy as GAT+, Gopher for Chrome, BetterCloud or Fleet or other such professional tools, but it has two advantages. It's free, and, for a lot of people, easier than doing the management with GAM.

**GAM/GAMADV-XTD3** can, of course, do all this, but it requires a steady hand.

If you don't want to create a Sheet copy, the script is also available here in this repo.

**DO NOTE!** If you copy the script from here, instead of copying the entire Sheets file, you will have to enable the API manually. Here's how you do that. Click the following menus.

Tools / Script Editor Resources Advanced Google Services

Then click the button for

Admin Directory API

Ok and save.

**PRIVACY POLICY**

You are in full control of all the data. The script is only accessing data you yourself have access to. No data is sent anywhere, except between you and Google. No matter if you create a copy of my Sheet or my scripts, I will never gain access to any of your data. All data reading and writing is done by you on your own account.

(Most of the code in this little tool was shared elsewhere, and I'm only publishing it to make it easier to find and use. All the Sheets stuff, however, are my own ideas. :-) )