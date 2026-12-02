# in-class-activities
## Devlogs
### W1
#### In-Class Activity
"Hello World!"

1. After removing the camera as one of the Cat's (Gameobject) children, the camera no longer is a "dependent" on the Cat. This means that when the cat moves, the camera will not move accordingly with the cat. This is why when running the game without the camera as a child of the cat, the camera no longer follows the cat.
2. https://acrodream1.itch.io/w1-class-activity-current

### W2
#### In-Class Activity

1. The reason that the variables r, g, and b are floats because RGB values use numbers ranging from 0.0 to 1.0. Because the variable type int cannot store decimals, the variable type float fits.
2. The _bounce variable is a int variable because each bounce from the ball increases by one. One is an integer value and there is no such thing as half or a quarter of a bounce.
3. The reason why that line of code was broken because it is impossible to cast one type of variable into another type. A double cannot be cast to a float the same way that an boolean value cannot magically turn into an integer.

### W3
#### In-Class Activity

##### Methods discussion || Table 1
1. The parameters of the GetResponse method should be declared as "int relationshipLevel" and "bool knowsSecret". The return type of the method should be "string".
2. The parameter of the SetLightDimness method should be declared as "float sanity". The return type of the method should be "void".
3. The parameter of the DidPlayerHitBeat method should be declared as "float time". The return type of the method should be "bool".

##### Components & Classes metaphor || Table 1
1. Components are the body parts of a human vessel and the classes are its properties. The classes can define if the body part moves, it if has bones, if it has skin, and many more.

##### Devlog Question
1. I think the reason why the balls get brighter the more they bounce because the BallW3 script changes the brightness of the ball based on its average speed. The ball's color is multiplied by the result of "GetColorMultiplier", which can return 1.5 instead of 1.0, making the balls brighter if they pass the speed threshold. At a certain point, the speed of the ball with reach great speeds and will always pass the ball's speed threshold, changing the ball's brightness.

### W4
#### In-Class Activity

##### Collision discussion || Table 1
1. The solution I came up with was that the cat and the ball should have a rigidbody (since they should be affected by physics). I also decided that the ball and the goal should have a collision set with IsTrigger property on.
2. At first, I couldn't properly collide and kick the ball. Then, I realized that the ball needs a rigidbody in order to simulate physics on the ball.

### W6
#### In-Class Activity

##### Deer Class Notes
DeerW5: So when I was reading the directions for creating the deer class, what I thought was to make the deer move through its transform property. The deer class should inherit the MonoBehavior class so it can be attached as a component. Because the directions are asking for a changable value in the inspector, I will declare a variable using [SerializeField] to expose the variable. To make the deer move, I will declare a nav mesh agent, get the deer mesh on start using Start() and move the deer using SetDestination().
1. The class needs a private variable that stores the target transform and exposes the variable to the inspector with [SerializeField]. Another member variable is a private variable named "agent" that stores the Navigation Mesh Agent of the deer.
2. This class needs the method Start().
3. The Start() method sets the agent variable to the navigation mesh and sets the destination of the deer using SetDestination();

*For activity purposes, Speed is not elaborated here*


CatW5: I am most likely going to make the cat take in the input axis and using the transform, translate the cat's position.

### W7
#### In-Class Activity

##### Class resource guide google document: https://docs.google.com/document/d/1_tBpKPam_XOvv1F1GfLHlH7EezarfYFHKBYlpzPdyPM/edit?tab=t.0

##### BatW6 Documentation
Before beginning to make the bat class, some things that I will make sure that the class will need an Update() function for animation. In the bat class, I am going to need a chase method and a stop method. To do the chase method, I am going to need the player's position so that it is possible to get the direction where the player is.

1. Some member variables this class is going to need is a speed variable and a direction variable. The speed will determine how fast the bat moves and the direction variable will determine where the bat should travel.
2. The methods that the bat class is going to need is the Start() method and the Update() method.
3. The Start() method should initialize the bat chase and the Update() method should animate the bats.

### W8
#### In-Class Activity

Devlog Response: The code in step 2 was wrong because the code only took into account the world space and not the relative space. The code only told the muskrat to move forward according to the world space. Instead, the code was supposed to move the muskrat depending on the lookvector of itself instead of the 'lookvector of the world" (Vector3.forward).

### W9
#### In-Class Final Report

Google Drawings Link: https://docs.google.com/drawings/d/1lyUvX9xFl_Ke62FUQqgeqB9A1h8SJJEp1YE0m3SWVpc/edit

Changes during class:
	* Added custom terrain and baked meshes
	* Edited the katamari object to support a collectibles list and now has ~3 working methods
	* Added a rigidbody and an animator to the mesh of the player (not the player instance, but the mesh which is a child)

### W10
#### In-Class Final Report (Part 2)

Updated Google Drawings Link (There weren't many edits so I made my own version): https://docs.google.com/drawings/d/1gOOYwYs2AcDjrHOuUTsuXqtptzxP3A7B5KuaoaUuw0M/edit

Changes during class:
	* Finished scripting the NPC script
	* Additional world building + Terrain editing (Flatening terrain)
	* Finished the explosion vfx for the npcs

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 