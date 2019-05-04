# Overlay
The overlay can display the monster health, harvest box information and mantle cooldowns and timer (only the ones you have equipped). You can enable/disable the whole overlay by checking/unchecking the "Enable in-game overlay", it will affect ALL widgets in the overlay. If you just don't want a specific widget then you can just disable it in the `config.json`.

# Overlay Widgets
## Monsters health
![monsters health widget](https://i.imgur.com/CzTXH2x.png)

## Harvest Box
![harvest box widget](https://i.imgur.com/i97bG5J.png)

## Mantles cooldown/time until expire
![mantle cooldown and time left](https://i.imgur.com/wrDx8cu.png)
# Disabling widgets and changing it's positions
Open the `config.json` inside HunterPy root folder and search for the widget key. You can do it while HunterPy is running and the widgets will be changed dynamically.

## Monster health
```js
[...]
"MonstersComponent": {
            "Enabled": true, // Changing this to false will disable the monster widget
            "Position": [
                335, // this is the X position in pixels
                10 // this is the Y position in pixels
            ]
        }
[...]
```

## Harvest box
```js
[...]
"HarvestBoxComponent": {
            "Enabled": true, // Change this to false to disable it
            "Position": [
                1110, // this is the X position in pixels
                30 // this is the Y position in pixels
            ]
        }
[...]
```
## Mantles cooldown/timer
There are two mantles widgets, one for the equipped on the slot 1 and the other for the slot 2.
### Primary Mantle
```js
[...]
"PrimaryMantle": {
            "Enabled": true, // Change this to false to disable the primary mantle widget
            "Position": [
                1170, // this is the X position in pixels
                500 // this is the Y position in pixels
            ]
        }
[...]
```

### Secondary Mantle
```js
[...]
"SecondaryMantle": {
            "Enabled": true, // change this to false to disable secondary mantle widget
            "Position": [
                1170, // this is the X position in pixels
                540 // this is the Y position in pixels
            ]
        }
[...]
```

# Soon(tm)
A more user-friendly way to disable, customize and re-position the widgets will be added.