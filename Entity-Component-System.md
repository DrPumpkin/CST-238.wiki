#Entity/Component System

https://github.com/GarrettFleischer/EntityFramework

Up until now we have been making extensive use of the Object-Oriented design principle. There is nothing wrong with this per-say, but there are other principles out there, one of which is an entity/component system.

Say we want to make a platformer game. In OOP the UML for our player character would probably look something like this:

    Player : GameObject
    +Move(Direction, Speed) : void
    +Jump() : void
    +Attack() : void

Simple enough. But what if we wanted to add powerups like a jetpack that lets you fly.  
Well, we could add a boolean m_canFly, or better yet, have a list of gathered powerups and add a bunch of if statements to our Move, Jump, and Attack methods to handle this.  
Ugh, code like that looks ugly and is not very maintainable if we want to release our "ÜBER OP Powerup DLC" in the future.

*"But wait!"* the metaphysical representation of you, the reader, says *"We have patterns for that, like a state machine or the decorator!"*  
*"Well,"* I reply *"what if we want our player to fly* ***and*** *shoot lasers out of his eyes?"*  
The state pattern doesn't handle situations like that very well as we can only be in one state at a time.  
The decorator pattern works. At least until your jetpack runs out of fuel and you don't want your player to fly anymore. It is extremely difficult to remove a decorator from an object after it has been added, or worse, a decorator buried within other decorators. D:

*"Well this sucks, I give up."* you say like a complete wimp.  
*"Objection!"* I shout and point dramatically. *"The contradiction lies in the title of this article!"*

Lets step back from the problem at hand and look at what an entity/component system is (hereafter referred to as "EC").  
An EC is made up of, wait for it, entities and components. An entity is nothing more than a unique identifier for an "instance" in your game. Components are simply structs that contain data pertaining to to their name.  
*"But if entities and components are just data, how do they* ***do*** *anything?"* You ask with arms crossed and an impertinently smug grin.  
I'm tempted to ask why you're such a jerk, but I explain that there's more to an EC than just entities and components: there's also Systems.  
A system requests GetAllEntitiesWithComponents(...) from the entity manager class, and then performs operations on the components of those entities.

Ok, we have the basics down, but how does it apply to our problem?  
Well, one thing we must understand about entities is that they are completely modular. We can add and remove components at will, thus changing their behavior.

For our problem, all we would have to do in our PlayerCollision system is:
    
    [Pseudo code]  
	Update()
    {
        List<EntityID> players = Manager.GetAllEntitiesWithComponents(PLAYER);
		List<EntityID> powerups = Manager.GetAllEntitiesWithComponents(POWERUP);
		
		foreach(player in players)
		{
			foreach(powerup in powerups)
			{
				if(Collision(player, powerup))
				{
					Manager.AddComponentToEntity(player, new PowerupComponent(powerup.type));
					Manager.DestroyEntity(powerup);
				}
			}
		}
	}

Cool right? Now we can add and remove powerups from the player and let the systems handle these changes!

We could do more than just powerups though. What if we wanted to play a cutscene before the boss fight?  
Well, we don't want the player to move while this is happening, so we simply remove the MovementComponent from the player, then add it back when the cutscene is over.

So no more modifying the Player class to handle new powerups or specific situations, we simply create new components and update their related systems.

Hope at least some of you find this article informative, or God forbid, actually *useful*.

***

Praise and acclamation may be inserted below.
Dissenters will be shot. 
        