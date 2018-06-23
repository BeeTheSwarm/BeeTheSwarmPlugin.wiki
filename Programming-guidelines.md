### Programming guidelines ### 

If you want to use the call of our plugin in the script, be sure to add this code:

`using BTS;`

In the first scene that is loaded, when your game is opened, add the following code to and object that is enabled in the scene
```#!C#
void Start(){
BTSPlugin.Init(" *your Game Token* ", () => {

        });
}
```
*your Game Token* you created [here](https://github.com/BeeTheSwarm/BeeTheSwarmPlugin/wiki/BeeTheSwarm-Developer-Dashboard).

Now we are done with BeeTheSwarm Plugin initialization and are ready to setup events tracking.

* Show Plugin in Game *

For showing BeeTheSwarm Plugin in your game, use this code

```
BTSPlugin.Show();
```

* Show how much bees player have *

For showing how much bees players have in BeeTheSwarm Social Network, use this code:

```
BTSPlugin.ShowUserBeesCount();
```

*Check login in BeeTheSwarm Plugin*

To check if the player login in BeeTheSwarm plugin, see the code snippet below

```
BTSPlugin.IsUserLoggedIn()
```
value can be *true* or *false*

*login/logout events in BeeTheSwarm plugin*

If you need to do something, when player login/logout BeeTheSwarm plugin, use this events:

```
BTSPlugin.OnUserLoggedIn
BTSPlugin.OnUserLoggedOut
```