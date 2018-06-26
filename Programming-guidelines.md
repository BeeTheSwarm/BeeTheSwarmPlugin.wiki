### Programming guidelines ### 

All BeeTheSwarm API is available inside the BTS namespace, so make sure you add the following directive before referring to any Bee The Swarm API:

`using BTS;`

First of all, you need to Init plugin, our recommendation is to do it on your game start.
```#!C#
void Start(){
BTSPlugin.Init(" *your Game Token* ", () => {

        });
}
```
*your Game Token* you created [here](https://github.com/BeeTheSwarm/BeeTheSwarmPlugin/wiki/BeeTheSwarm-Developer-Dashboard).

Now we are done with BeeTheSwarm Plugin initialization and are ready to set up the events tracking.

*Show Plugin in Game UI*

For showing BeeTheSwarm Plugin UI in your game, use this code

```
BTSPlugin.Show();
```

*Add Bees to player*

To reward the player with bees for complete some task, use this code:

```
BTSPlugin.AddBees(int rewardCount);
```
*rewardCount* - award number of bees 

*Show how much bees player have*

For showing how much bees players have in BeeTheSwarm Social Network, use this code:

```
BTSPlugin.ShowUserBeesCount();
```

*Check login in BeeTheSwarm Plugin*

To check if the player logged in BeeTheSwarm plugin, see the code snippet below

```
BTSPlugin.IsUserLoggedIn()
```
value can be *true* or *false*

*login/logout events in BeeTheSwarm plugin*

If you need to do something, when player login/logout BeeTheSwarm plugin, use the following events:

```
BTSPlugin.OnUserLoggedIn
BTSPlugin.OnUserLoggedOut
```

In BTS Social Network Plugin implemented a system of bee awards, which the player can receive in random values from the chest.

To add a chest to the player for coompleting the task, see the code snippet below

```
BTSPlugin.AddChest(count => {
                
            });

```

*count* - the number of chests that the player has + 1 new chest

For showing how much chests players have in BeeTheSwarm Social Network, use this code:

```
BTSPlugin.GetChest(count => {
                
            });
```

*count* - the number of chests that the player has become.

When you want to reawrd the player with a chest with a random number of bees, use this code

```
private List<BTS.ChestReward> m_chestRewards;
private int m_winReward;

...

BTSPlugin.OpenChest((list, winId) => {
            m_chestRewards = list;
            m_winReward = winId;
            
        });
```
*note* : in `list`  - you get 3 chests with random bees rewards. `winID` - contains the index of the array `list`, which is equal to the chest, from which the reward of bees will be added.

In order to use the events described in [BeeTheSwarm Developer Dashboard](https://github.com/BeeTheSwarm/BeeTheSwarmPlugin/wiki/BeeTheSwarm-Developer-Dashboard) , use this method:

```

```
