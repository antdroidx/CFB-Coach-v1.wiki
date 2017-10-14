Debugging would be help!

There's two ways you can help, but they are not easy.

1) ROOT METHOD. The easier one.

If your phone is already rooted, then just use a root file manager, and copy the save file(s) from this location:
/Data/Data/antdroid.cfbcoach/files/

There will be files called "saveFile" and "saveLeagueRecruiting". I would need the appropriate saveFile and the recruiting file as well. The recruiting file is generated automatically following the prior recruiting phase of the last game you played.


2) ADB METHOD. requires android sdk or some version of android ADB.

You need to enable developer mode on your phone. Typically this is performed by going into Settings -> About -> Software Information and then tapping the Build Number ten times in a row. A new developer setting will show up in your Settings menu now. Then you can enable USB DEBUGGING.

Next, you'll need to plug your phone into your computer via USB, and be know how to use command prompt.

at Command Prompt:

adb shell

within shell:
run-as antdroid.cfbcoach   --> you will now be in the /Data/Data/antdroid.cfbcoach file location
cd files -> go to the files directory where saves are stored
cp saveFile(X).cfb /sdcard/   --> (X) is a save number starting with 0. this copies it to your sdcard where you can access easily.
cp saveLeagueRecruiting.cfb /sdcard --> saves the recruiting save file to sdcard.

