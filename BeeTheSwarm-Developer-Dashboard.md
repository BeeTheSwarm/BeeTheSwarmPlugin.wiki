To use BeeTheSwarm Plugin in your games, you need to register in BeeTheSwarm Developer Dashboard, and create "Game Token".

### Register in BeeTheSwarm Developer Dashboard ### 

1. Point your browser to [BeeTheSwarm Developer Dashboard](https://partners.beetheswarm.com), and create your developer account by clicking on *Sign Up* Button

![](https://i.gyazo.com/45dfe57ee7f241c75afd3176923b5054.png)

On a *Register Page* fill in all the required  fields and then click the *Sign Up* button

1. Company/Developer *name*

2. Company/Developer *email*

3. *Password* and *Confirm Password*. These 2 fields must match.

![](https://i.gyazo.com/dea2d9e7e1efc511c9a902fdd9960897.png)

After registration is complete proceed to the main page. 

2. Register your Game by clicking *Add* button

![](https://i.gyazo.com/f4b94fb7c260698b5d1c5bdef2c8979d.png)

Fill in your *Game Title* and *Description* and click on *Save* button

![](https://i.gyazo.com/a546e09d59ef93c9e32ee2ce7e4a0f96.png)

If succeeded, you will be redirected to the *Games*page. *Game Token* will generate for your game. 

![](https://i.gyazo.com/c6a8ea67b5f8d886ef59b23567ccd9f9.png)

Now you need to insert it into the plugin settings as described with [Programming Guidelines] (https://github.com/BeeTheSwarm/BeeTheSwarmPlugin/wiki/Programming-guidelines) article .

### Game Settings ### 

1.  *Edit Game* ![](https://i.gyazo.com/a3b9ae51607a7113c35b2f7c6ed4a55d.png) 

On this page you can change *App Title*, *Description* and *Refresh token*

![](https://i.gyazo.com/6f65d04086633f20235f90b0fc297a58.png)

2. *Manage Game Settings* ![](https://i.gyazo.com/a40d5ccd7e5057b3dd2e8ca139088981.png)

![](https://i.gyazo.com/e55a7531f51b4c95739b0ce0bcb29ca4.png)

On this page you can also set:
   * Game bees limit: the number of bees that players can earn in your game. Note that the maximum number of bees is 10000. To increase this value, please, contact us by email: developer@beetheswarm.com
   * Daily bees limit: the number of bees that players can earn daily. Note that daily bees limit is 1000. To increase this value, please, contact us.
   * Transaction limit: the number of bees that players can earn by the transaction. Transaction limit is 10. 

To change this limits, click on button *Edit setting* ![](https://i.gyazo.com/320d5613b6b9ac3895468c1bccccb763.png)

3. *Manage events* ![](https://i.gyazo.com/9fbe542acb2ac3024cb684f464f793bc.png)

On this page, you can create events for your game by clicking on button *+add event*

![](https://i.gyazo.com/727a2463fcf8a59243bf98a986d97cd0.png)

Use this if you want to reward players a certain number of bees for complete some event.

For example, your game is Match-3 with many levels. Each level player can complete on 1,2,3 stars. For each star on each level, you can set a certain reward of bees, like 1 star - 1 bees, 2 star - 3 bees, 3 star - 5 bees.
Let`s do this. Fill *Value* and *Refresh(Days)* 

*Refresh(Days)*: if you want to reward the player with bees again after a certain time, use this field.

![](https://i.gyazo.com/25bd137f3aaba9320979f445945a5b96.png)

When complete, click on *Save*. 

![](https://i.gyazo.com/0a743d6338289175978b3f9cba9283bb.png)

Click on *Manage rewards* ![](https://i.gyazo.com/91c9a8216e046c9b4c03e2df1e6f095c.png) for set certain reward of bees.

Click on *Add reward. In popup fill "Score" and *Reward*. 

![](https://i.gyazo.com/1ddde66ed912cbf35e91d7c24818a947.png)

Do it as many times as necessary. When finished, it will look similar to a screenshot below.

![](https://i.gyazo.com/a5530fef8260afa69c21625f9ebde719.png)

To finish customizing the events, go here.

You can make as many events as you need.

![](https://i.gyazo.com/ee1581357546ec2baa958baae721c201.png)

That is all setup action you need to make with the BeeTheSwarm Developer Dashboard. 
Let's go back to Unity and implement BeeTheSwarm plugin.

Next step goes [here](https://github.com/BeeTheSwarm/BeeTheSwarmPlugin/wiki/Programming-guidelines).


