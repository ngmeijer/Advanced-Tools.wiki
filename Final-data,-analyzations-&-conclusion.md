<h1>Negative reinforcement</h1>

While collecting data for negative reinforcement, I found that the 'high damage' tests didn't yield any useful results for the amount of episodes (=1200) (or at least not significant) while learning from the environment. The agent would keep colliding with rocks, and the episodes would take the same amount of time at the end of training as at the start. That is because after 2 hits, the episode would end which really limited the learning capacity of the agent. For that reason, I decided to move forward only with low damage combined with either a high or a low punishment for hitting the rocks. This also decreases the amount of graphs/data visualizations I have, which is a good thing because there are a lot.

So for negative reinforcement, I will visualize the following scenarios:

* Low rock damage, high punishment
* Low rock damage, low punishment
* Low rock damage, high punishment with health potions
* Low rock damage, low punishment with health potions.

As described earlier (in another post), the health potions themselves do not provide any reward but rather a health boost which allows the agent to survive longer. This should teach the agent some form of survival instinct. Specifically, it is related to a form of delayed gratification, since it allows the agent to spend a longer amount of time in the environment to maximize its cumulative reward. In hindsight, I realize that using health potions in an environment that only allows negative reinforcement has no effect, since there is no way to *maximize* its reward, but rather only *minimize its negative cumulative reward*. 

<img width=1300 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/2134d42f-d8e7-4017-83f2-c3c7a55447ab>
<img width=1300 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/fda8bfb3-c1b7-4b79-ad98-1a338969e99a>
<img width=1300 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/f08a2111-fc03-4e51-acf0-6d7d99ecc083>

<br>
<img height=1000 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/0cebd4c7-9f2c-4bb1-a110-005f37d2424d>
<img height=1000 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/9085e206-004f-47a0-9e38-2e06c62ddba7>
<img height=1000 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/f72b33b7-70ac-4d7d-be2f-46ff31e7ef16>


<h1>Positive reinforcement</h1>

As for positive reinforcements, the data sets I collected are from the following scenarios:

* low collectible reward (0.1)
* medium collectible reward (0.5)
* high collectible reward (0.9)

Analyzing the total amount of found collectibles and the cumulative reward, it seems that there is a linear connection between the size of the reward and how motivated the agent is to explore the area to find collectibles. This is confirmed by both the trendlines in the graphs, as well as the boxplots. Reading the boxplot, rewarding the player with a high reward (0.9) results in:
- a median of ~2.7 collected coins, while only rewarding 0.5 results in a median of ~1.1.

In the boxplot for the high reward, there are quite a lot of data outliers, meaning that there were several episode instances in which the agents were able to collect up to 19 collectibles. Compared to the lower rewards, that's exceptional performance since those only resulted in 9 collectibles for 0.1 reward and 13 collectibles for 0.5 respectively.


![PositiveReinforcement-Collectibles](https://github.com/ngmeijer/Advanced-Tools/assets/58357808/9f7dfa86-d0b8-48f9-9bde-fe6e1fd4ea43)
![PositiveReinforcement-CumulativeReward](https://github.com/ngmeijer/Advanced-Tools/assets/58357808/7dadb37d-4ce7-4d17-9c5f-57086d758f35)# 
<img width=400 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/3275cd64-ab52-4664-8d09-ab3bb3061940>
<img width=400 src=https://github.com/ngmeijer/Advanced-Tools/assets/58357808/8ccadfc5-6d9a-468c-a6be-2040810fe6d2>


<h1>Mixed reinforcement</h1>