# How to save your custom "preferences.txt"

The Application should be able to detect if the "preferences.txt" changed. So, just start your sketch (should have a red icon) and set your Arduino IDE.

Once you close the IDE, the application should ask if you want reload the preferences. Just press OK and you see your current settings.

Some parameters are checked, they are the parameters that will be saved in a new file. If you want more or less, just check/uncheck the parameters.

Now you can press "SAVE preferences" and a file `.preferences.txt` is generated with the checked parameters.

## Save changes

From now, every time you start your sketch, a new preferences file is generated in a temporary folder with your preferences marged with the default preferences.

If you want change something, you have to do it in the application (double click on a preference and press "SAVE").