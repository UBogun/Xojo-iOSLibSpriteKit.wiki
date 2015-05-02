Most action games invoke some kind of timer for their frame changes, and with SpriteKit you can do so too. But you don't need to. If you want to handle updates manually, you should preferably use the _UpdateForScene_ (time as Double) event of the current iOSLibSKScene which is forwarded to the control if you use a iOSLibSKViewer. And if you want to try out that style have a look at this brilliant [Space Invaders Swift tutorial](https://maniacdev.com/2015/04/tutorial-make-a-space-invaders-game-with-swift-and-spritekit-with-physics-particles-and-more).  
  
For the Space Shooter demo (images and sounds found at [OpenGameArt](http://opengameart.org), another great resource for game developers, full credits in the source), I chose another method: All the objects except for the star background are event- and action-driven, no additional timer needed.  
  
This time I could include the image files and you find the demo in the project. Therefore here just the basics:  
  
Look at the _SpaceShooter_ method in _SpriteKitView_.  
Again, I start with creating a new scene (this time I buffer it in the property _SpaceShooterScene_ only to show you you can, but this would not be necessary). I name it and give it a backgroundcolor (sorry you have to take the way via iOSLibColor; I will try make this easier in a further refinement).  
  
I then switch to the method _CreateFighter_ where the SpriteNode for the fighter is created and a few properties are stored. For the textures, I could rather use a TextureAtlas but again, this all will be refined.  
I want my fighter to interact with the world around it – or rather, it should be destroyed when an enemy bullet hits it. That's why I create a rectangular iOSLibSKPhysicsBody with the size of the sprite's frame.  
  
In the view itself, I created some binary constants:  
`ObjectCategory = 1`  
BulletCategory = 2`  
BorderCategory =4`  
and so on.

There are different kinds of bitmask properties throughout SpriteKit, all being a UInt32 which means you can define 32 different object categories in a scene or game. By giving _FighterBody_ the CategoryBitMask value of FighterCategory, I register it under this class. If you want to add other fighter types in your own space shooter game, they should be of the same category.  
You can register a PhysicsBody for different classes by simply ORing the categories.  
  
I don't want gravity to pull on my fighter, so I set its _AffectedByGravity_ property to false.  
  
Back to _SpaceShooter_ method:  
I want to have a background of falling stars simulating movement through space. I'd rather have them on a different layer so the spaceships will be over them, closer to the viewer. That's why I attach an empty new SKNode with the name of _SpaceLayerName_ to the scene.  
  
Then I take care for the enemy and create a first one already: I jump to _CreateEnemy_. This method will also be called by the _CreateStar_ method from time to time for a continuous supply of enemies.   
  
Here I do basically the same like in _CreateFighter_, but this time a Dim a New Sprite (and do not initialize a property) which gets the name _Enemy1Name_. Yes, this time several sprites will have the same name – the name property does not have to be unique but can be a classname too.
I position the new enemy a bit above view height and immediately prepare an action for it: I want it to move vertically down to a random height above my fighter. When it's done with this move, I want it to call my _Enemy1MoveEnded_ Block which we will look at next:  
  
Here's only two more method calls: _EnemyShoot_ and _CalculateEnemyMove_. Aha! When an enemy has come to the end position of a move, it will fire a shot and then move to another position. We will look at both in detail in a minute.  
  
I predefine a few more actions – one for moving the fightershot above the top of the screen, one for the opposite with the enemybullet, and attach a soundaction to my fightershot.

I then call the _CreateEnemy_ method – would be boring so alone in space –, and after using the initializer I use another convenience method of SpriteKit: Usually, I would have to remove all the bullets that have left the view manually, or they would gradually slow down my game. By setting _ShouldCullNonVisibleNodes_ to true, SpriteKit does this for me automatically.  
  
Here we go: _PresentScene!_ Fighter is there, enemy appears, fires and yes, not let's take a lot at that method closely:  

  
_EnemyShoot_  
Here I retrieve one _Enemy1_ (yes, this does not have to be the one that called the _Enemy1MoveEnded_ block. This adds a bit randomity.) and create a bullet for it. I give it the category _EnemyCategory_ and make it register for contacts with Fighter- or ObjectCategory.  
Here's where the categories come into play: If every contact between each two objects would fire a contact event, my code would test for meaningful contacts all of the time and barely be able to do anything else. With the help of those bitmask properties, you tell SpriteKit only to notify you in case of contacts between objects of matching classes.  
(BTW: Don't be surprised: There are no objects in this demo yet. Maybe you like to add some asteroids?)  
Bullets will move fast, and I don't want them to miss contacts that could happen between two frames, so I set the PreciseCollisionProperty to True. I position the bullet at the bottom of the enemy and let it fly.  
  
_CalculateEnemyMove_  
There can be more than one enemy on screen, and I don't know which one is idle. Therefore this time I retrieve an array with all enemy1s currently alive and cycle through this array until I find one that's idle: it's _ExecutesActions_ property is false.  
I look for my fighter's position and calculate a position somewhere, but not necessarily exactly above it and chose a random value for the y position.  With some vector calculations (if you want more information, look at the animation example and jump to the raywenderlich tutorial mentioned there. You'll find a link to an excellent explanation of the maths behind.) I calculate a move action which will run the _Enemy1MoveEnded_ block again on completion and run the action, saving it to the node under the name of "EnemyMoving".  
  
And that's all there is for the Enemies. Where and when do they spawn? We only know for the first but there's another method we did not look at: _CreateStar_. CreateStar is called by the UpdateForScene event when the SpaceShooterScene is running. And it does this:  
  
When a random value is between a certain range that looks nice to me, an iOSLibSKShapeNode with a circular shape and a random, small radius is created, extended with a random glow radius and positioned above the screen. Then the action I saved under _StarFallName_ is cast on it – it simply lets the star fall below the bottom.  
  
If the random value is between other, smaller ranges, I even add one erratic move to one of the visible enemies, create another one until _MaxEnemies_ is reached or, if there is no enemy at all and because I don't want to wait until the randomizer reaches the appropriate range, I call the createEnemy method but now as a block from within an action that is delayed 1-3 seconds. This way the player can have a short break too.  
  
That's all for _StarFall_ in general. _I don't want to hide from you that there seems to be a problem here: Checking the game in Activity Monitor shows rising, but back-and-forth-jumping memory consumption. Using Instrument's leakage monitor tells me it is CGPath:Circle that's leaking very often. Fun thing is I don't call CGPath:Circle but use the SKShapeNode constructor that builds a circle shape on its own. I am uncertain if this is a problem of the Simulator, a problem of my implementation or no problem at all. Hints on real device behavior would be very welcome!_  
  
Almost done now! But how do we move the Fighter? Look into the control's TouchesEnded event: If SpaceShooter is running, I call the ProcessSpaceShooterTouch event with the touchinformation I received.  
Admittedly, moving by tapping and shooting by multiple tapping is only good for the Simulator. On a real device, you would probably want to use the MotionDetector or another strategy. And it's time for another statement:  
_I could not test on an iOS device yet, so I could not verify if the motionBegan event works. If you can, please tell me and I will add the MotionEnded event too._  
  
Inside ProcessSpaceShooterTouch, you won't find much new to you. Again I calculate the position and speed from the touch I received and make the fighter move to this position, but this time with a textureaction that animates its move. When the move ends, _FighterMoveEnded_ is called which resets the texture to normal.  
  
And if it was a multiple tap, _FighterShoot_ is called which is exactly like enemyshoot except at the beginning I check if the property CanShoot is true. CanShoot is set to false by a shot but after _FighterReloadTime_ a block is being called that resets it.  
  
And the last thing? If the _AnalyzeCollision_ method which is being called by the _DidBeginContact_ event handler:  
  
This method may look puzzling at first but it's no that wild. The iOSlibSKPhysicsContact that is returned by the event gives me two objects, and I don't know if for example an enemybullet collided with a fighterbullet or a fighterbullet collided with an enemybullet. By finetuning the BitmapMasks you can probably streamline this method. For now I simply check all the possibilites and make the hit object disappear.  
  
Clearly, this demo is a very rough one. There's no game over, there's no levels, no different enemies, no more sounds … but I have included a few more images from opengameart.org – why not build a score counter (Hint: iOSLibSKLabelNode), a shield, different enemies, remove the bug that sometimes makes bullets get stuck at the top of the view, more sounds … I would be pleased to see what's possible!
  
