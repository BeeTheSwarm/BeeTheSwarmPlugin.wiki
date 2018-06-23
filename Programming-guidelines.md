### Programming guidelines ### 

In the first scene that is loaded, when your game is opened, add the following code to and object that is enabled in the scene
```
#!C#
void Start(){
BTSPlugin.Init(" *your Game Token* ", () => {

        });
}
```
*your Game Token* you created [here](https://github.com/BeeTheSwarm/BeeTheSwarmPlugin/wiki/BeeTheSwarm-Developer-Dashboard).