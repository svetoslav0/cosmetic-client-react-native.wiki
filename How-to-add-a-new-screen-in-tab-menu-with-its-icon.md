When you need to add a new screen to the bottom tab menu, you must follow these instructions:
1. Add the screen name in `/routes/config/TAB_SCREENS_NAMES.js`;
2. Add new object to `/routes/config/TAB_BAR_ICONS.js` the key must be the name of the screen (it is strongly recommended to import it from `TAB_SCREENS_NAMES.js`) and the value should be an object with the following properties:
 - `element`: the icon set that contains the icon (ex. `FontAwesome` or `AntDesign`)
 - `iconName`: the name of the icon that will be imported
3. Import the icon set in `/routes/config/ScreenOptionsBuilder.js` if missing
4. Add the new screen in `/routes/TabNavigator.js`. The screen name must be the same as in `TAB_SCREENS_NAMES.js`. That's why it's strongly recommended to import it.