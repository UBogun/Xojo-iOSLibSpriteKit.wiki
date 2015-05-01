Most action games invoke some kind of timer for their frame changes, and with SpriteKit you can do so too. But you don't need to. If you want to handle updates manually, you should preferably use the _UpdateForScene_ (time as Double) event of the current iOSLibSKScene which is forwarded to the control if you use a iOSLibSKViewer. And if you want to try out that style have a look at this brilliant [Space Invaders Swift tutorial](https://maniacdev.com/2015/04/tutorial-make-a-space-invaders-game-with-swift-and-spritekit-with-physics-particles-and-more).  
  
For the Space Shooter demo (images and sounds found at [OpenGameArt](http://opengameart.org), another great resource for game developers, full credits in the source), I chose another method: All the objects except for the star background are event- and action-driven, no additional timer needed.  
  
This time I could include the image files and you find the demo in the project. Therefore here just the basics:  
  
Look at the _SpaceShooter_ method in _SpriteKitView_.  
Again, I start with creating a new scene (this time I buffer it in the property _SpaceShooterScene_ only to show you you can, but this would not be necessary). I name it and give it a backgroundcolor (sorry you have to take the way via iOSLibColor; I will try make this easier in a further refinement).  
  
I then switch to the method _CreateFighter_ where the SpriteNode for the fighter is created and a few properties are stored. For the textures, I could rather use a TextureAtlas but again, this all will be refined.  
I want my fighter to interact with the world around it – or rather, it should be destroyed when an enemy bullet hits it. That's why I create a rectangular iOSLibSKPhysicsBody with the size of the sprite's frame.  
  
In the view itself, I created some binary constants:  
`ObjectCategory = 1
BulletCategory = 2
BorderCategory =4` 
and so on