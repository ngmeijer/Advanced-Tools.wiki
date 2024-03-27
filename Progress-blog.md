<h1>27-03-2024</h1>

Today:
* Brainstorming
* Installing MLAgents package and dependencies
* Starting with test project

<h1>Brainstorming</h1>
Today, I started brainstorming some potential machine learning applications I could work on for this course. I decided rather quickly on a concept, so the bouldering idea is the most worked out.
Those ideas were:

<h2>AI learns to climb/bouldering</h2>
Agent is placed in a boulder climbing hall. Has 2 arms and 2 legs. Lose points for every time they go outside the starting zone on the floor (or stay there for too long), and the simulation starts over. Gain points for grabbing a climbing point and not touching the floor. 

Parameters: 

*  Amount of climbing points. Correlates with the size of the climbing area. 
*  Arm strength vs leg strength vs balance between both.
*  Time the agent is allowed to rest?

<h3>Proposal sentence:</h3>

> Implement Deep Q-Networks in Unity on a machine learning agent to enable it to learn ‘bouldering’, on walls of increasing difficulty with different parameters for samples (attempts to reach the top), and compare the times the top of the walls has been reached for each difficulty with the total amount of samples for that difficulty, with different parameter values.

<h2>AI learns to avoid bullets – Bullet Hell</h2>
Get points for every second not getting hit. Lose points for every bullet that did hit. Simulation ends when health <= 0. Should eventually learn to find cover. 
Parameters: 

* Move speed
* Amount of cover points

<h2>AI plays The Floor is Lava</h2>

<h3>Proposal sentence:</h3>

Parameters:
*  Amount of coins
*  Lava appearance speed
*  Move speed
*  Jump height


> Implement Deep Q-Network (?) on a “the floor is lava game” in Unity and let it survive for as long as possible and getting as many coins as possible with different parameters for samples (game simulations played) and move speed vs jump height, coin worth, lava area size, and compare the different results with their respective parameters.


<h1>Installing MLAgents package and dependencies</h1>
The setup and test project is based on a tutorial from 

[CodeMonkey](https://www.youtube.com/watch?v=zPFU30tbyKs&t=354s)

I spent a few hours trying to get the MLAgents package from Unity working, which threw some errors at first. It ended up packages being incompatible with eachother so when that was fixed, I could get started on starting a test project, since this is my first encounter with Machine Learning.

<h1>Starting with test project</h1>
To familiarize myself with the machine learning concept, I started with a simple "Move to position" AI brain. I wanted to get the basics down first before moving on to my actual concept, which is climbing walls with increasing difficulty.
For now, I used the tutorial video mentioned earlier.
<br>

<img src="https://github.com/ngmeijer/Advanced-Tools/assets/58357808/263fe54a-547c-4bca-be06-91a139348354" width="600">



```csharp
public class TestAgent : Agent
{
     [SerializeField] private Transform _targetTransform;

     public override void OnEpisodeBegin()
     {
          transform.position = Vector3.zero;
     }
     
     public override void CollectObservations(VectorSensor sensor)
     {
          sensor.AddObservation(transform.position);
          sensor.AddObservation(_targetTransform.position);
     }
     
     public override void OnActionReceived(ActionBuffers actions)
     {
          float moveX = actions.ContinuousActions[0];
          float moveZ = actions.ContinuousActions[1];

          float moveSpeed = 1f;
          transform.position += new Vector3(moveX, 0, moveZ) * Time.deltaTime * moveSpeed;
     }

     private void OnTriggerEnter(Collider other)
     {
          float reward = 0f;
          if (other.CompareTag("Wall"))
               reward = -1f;

          if (other.CompareTag("Target"))
               reward = 1f;
          
          SetReward(reward);
          EndEpisode();
     }
}
```

<img src="https://github.com/ngmeijer/Advanced-Tools/assets/58357808/f9851d27-b13d-40f9-af51-550bb372ae13" width="600">

To start searching for the target, 2 vectors (agent position and target position) are being passed in `CollectObservations()`. In reality, these vectors consists of in total 6 floats which are then passed to the brain. 

With this code, the agent tries to get positive rewards by colliding with the green cylinder. Colliding with the black walls only gets him a negative reward (of -1, these values of rewards are completely arbitrary and depend on each other to enable a balanced training model).

<img src="https://github.com/ngmeijer/Advanced-Tools/assets/58357808/b4ad8983-096f-4599-ba05-8a3c95a9bf62" width="600">

We can speed up training by using more than just 1 agent. For now, I settled with 16 seperate training environments.

<img src="https://github.com/ngmeijer/Advanced-Tools/assets/58357808/0368545c-342a-4106-b02b-90b9eaf3622b" width="600">


Now, it is time to start training!


https://github.com/ngmeijer/Advanced-Tools/assets/58357808/a8d3f416-66f7-498b-8d32-caabe3f305f3



For visualization, I assign a red material to the ground when the agent receives a negative reward, and a green material when it receives a positive reward. As you can see, all the testing environments are red right now, even after (already, because of mass-testing) 31 episodes. I expect that is because the agent does not know what to look for, and only wanders around. In an attempt to tackle this, I start by placing the target much closer than it was before.

<img src="https://github.com/ngmeijer/Advanced-Tools/assets/58357808/e006fb82-205e-412b-a54d-8ad6a4a3edf4" width="600">

When most agents have collided with it a few times, only green floors should start to appear. Let's see if that expectation holds up.


https://github.com/ngmeijer/Advanced-Tools/assets/58357808/114d4d95-764a-4629-ac83-67efc16f3cc6

Well, that's a bummer. The only thing that changed is that the agents are pretty much in one place now. Probably because the agent is unable to find the target and only gets negative rewards. So it's safest to stay where it is and at least not get punished...

I can always try forcing the initial learning process, by controlling the agents myself and manually move them towards the target. When they received the reward from that, I will leave them to figure it out on their own. I'll do that and then show the results here.


https://github.com/ngmeijer/Advanced-Tools/assets/58357808/350cb1e2-b4b2-43a9-9970-d15072be17b2


That fixed it! Before this video, I manually let them hit the target a few times. Now in this demonstration, they still struggle a bit in the beginning but around episode 90 they suddenly all start to understand and we only see green floors from then on. Now, let's make it a bit more difficult by placing the target back to where we placed it the first time.