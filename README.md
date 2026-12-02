# in-class-activities

## Devlogs

### W1

Write your W1 activity Devlog here.



1. The camera will not move with the cat, because as a child of the mother object cat, camera will move along with the mother object as a child object.
2. https://ilikeapple67.itch.io/w1-activity



### W2

Create future Devlog sub-headers with the three # symbols, then write your Devlogs below them.

1. The RGB variables are floats instead of int because integer are whole number, and changes to RBG variables are decimals/fractions. It is not a Boolean because boolean is true or false, not a number. It is also not Strings because String are texts, also not numbers.

2. _bounce variable is int not a float because you can't bounce 0.5 times, you always bounces in whole number, therefore you can't use a float. It can't also be boolean or String because it is not a true or false nor a text.

3. Error I get that was useful after Step 4 is missing semicolon. It is useful because missing semicolon is always a common error made in coding, and mentioning it can easily fix it without the process of finding it.


### W3

1. Table #12
   a. For parameters I will use a string as player's dialogue, int as friendship level, and a boolean if the player knows the secret. For return type I will use a string as the character's response.
   
   b. For parameters I will use float as player's sanity level. For return type I will use void since the method only changes the lightdimness, and doesn't gives a answer.
   
   c. For parameters I will use float as the time player hits the beat. For return type I will use a boolean as whether the player accurately hit the beat or not.

2. Classes are workers, objects are workplaces; only workers can go on workplaces. Class members are tools that workers use, and class methods are actions workers performs.

3. The ball gets extremely light if they bounce too many times because the ball is multiplying it's color, therefore it is going to get lighter and lighter.

### W4

table #12
1. For collider I put on trigger on the goal only because the ball has to collide with the cat while it has to go through the goal. I added rigidbody to the cat and ball because they have have to collide to each other and bounce.

2. The first time when I open the game, the cat was not moving the ball, and I fixed it because I realized I forgot to add rigidbody to the soccer ball.

### W6

1. First create 3 variables: float _movementspeed, Transform _target, and NavMeshAgent _navmeshagent. Second, set navmeshagent to the currcent object's navmeshagent by using GetComponent() in the Start() method. Last, use .SetDestination to set the destination to the _target's transform in the Update() method.

### W7

Plan for BatW6:
First create 4 variables: float for speed, Transform for player, boolean for isChasing condition, and a NavMeshAgent for agent. There have to be 4 method, a start method, update method, startChasing and stopChasing methods. In the start method set NavMeshAgent to the current object and set the agent speed as the speed variable. In the update method, check whether the isChasing is true or false, if it is true, start chasing, if it is false don't chase. Last in the startChasing method, set ischasing to true, and in stopChasing method set ischasing to false.

### W8

The problem with Step 2 is that it uses Vector3.forward. Vector3 moves player on Global Axis. Therefore I changed it to transform.forward which moves the player on Local Axis.

### W9

For this class I did:
1. Setup a plan for my 2D game for my final.
2. Find resources for my character sprite and animation.
3. setup characters using the spine app.

## W10

Since I already finished all the mechanic for the game including sound tracks and etc. So for this class I updated my character model and coded a better movement system.

## Open-Source Assets

* Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727
* Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153

