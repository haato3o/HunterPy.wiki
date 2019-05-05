# Auto-update
HunterPy will auto update whenever a new version is released.

## Settings
### Disabling/Enabling auto update
Auto update is enabled by default, but if you don't want it to update (not recommended) then you can disable it in the `config.json`.

### Branches
There are currently two active branches that you can choose, the BETA and the master.
+ **master:** It's the stable branch, everything in the BETA branch will be pushed to this branch when it's stable.
+ **BETA:** Has the latest stuff, used to test new features (not recommended for normal users);

```js 
"HunterPy" : {
            "Update" : {
                "Enabled" : True, // set this to false to disable auto-update
                "Branch" : "master" // Change this to BETA or master
            }
        }
```