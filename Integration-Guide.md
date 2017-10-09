Integration Guide:

1. Add Optional Depends On in your add-on txt file:

   ```
   ## OptionalDependsOn: QuickMenu
   ```

2. Use RegisterMenuEntry API in the initialization:

   ```
   --for keyboard mode, gamepad mode will show 'Empty'
   function QuickMenu.RegisterKeyboardMenuEntry(addonName, entryKey, showName, icon, callback)

   --for gamepad mode, keyboard mode will show 'Empty'
   function QuickMenu.RegisterMenuEntry(addonName, entryKey, showName, iconKeyboard, iconGamepad, callback)

   --for both keyboard mode and gamepad mode
   function QuickMenu.RegisterGamepadMenuEntry(addonName, entryKey, showName, icon, callback)
   ```

   *addonName and entryKey are used only for identification, they are combined to a single string to be used as a key. The key should not be duplicated with others.*

   *showName will be used in the settings menu.*

   *callback is a function that will be triggered if you use the menu.*

   Example:

   ```
       if QuickMenu then
           QuickMenu.RegisterMenuEntry("addon-name", "function-name", "Show Name In Setting Menu", "path/icon_file_name_for_keyboard.dds", "path/icon_file_name_for_gamepad.dds", callback_function_to_trigger)
       end
   ```

 