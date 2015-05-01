In many cases you will want your sprites to show some kind of running, walking, flying … animation, in other words, a texture animation that loops thorugh some animation stages while your sprite is in motion. Like this one:  
  
[Walking Bear](https://dl.dropboxusercontent.com/u/21200221/Xojo/walkingbear.mov)
  
It's easy to create such an animation!  
  
I am sorry I could not include the image files, but the license does not allow me to. Please head to this brilliant tutorial at [raywenderlich.com](http://www.raywenderlich.com/89222/sprite-kit-animations-texture-atlases-swift) and download the _bearimages.art_ zip file. You could also hop by at [Game Art Guppy](http://www.gameartguppy.com), create a free account there and download the images directly from the creator, but I cannot find the file there currently. Anyway, it's a nice place to get some starter images for your game experiments. And this short tutorial is a translation of the Swift tutorial into Xojo.    
  
Now open the folder BearImages.atlas you find there and, if you want to use the images on an iPhone screen too, remove the "~ipad" string from their names. Else they will not show up on an iPhone view.  
  
Drag the atlas folder into your new SpriteKit project.  
  
Create a new view and drag an iOSLibSKViewer onto it, name it "SpriteKitView", resize it and correct its constraints.  
  
In its open event, set the debug values as you like them. A full feature set would look like  
`  me.ShowsFPS = true`     
`  me.ShowsDrawCount = true`  
`  me.ShowsNodeCount = true`  
`  me.ShowsFields = true`  
`  me.ShowsPhysics = true`  
`  me.ShowsQuadCount = true`   
  
Now, during the open event the size of the view is unknown. Therefore add a _LayoutSubviews_ event handler to the control. This event fires when a view resizes its subviews due to a bounds change, and the first time that happens is when the view is fully initialized. Add the following line to it:  
` if me.scene = nil then CreateWalkScene`  
  
You can even leave out the condition so a new scene with the new dimensions of a view is created when the device changes its rotation.  
  
Now create a new View method _CreateWalkScene_ and fill it with the following:  

`    Dim WalkScene as new iOSLibSKSceneWithInterface (SpriteKitView) // Create a new scene`  
`    WalkScene.name = "BearAnimation" // and give it a name` 
` `      
`   Dim bear as new iOSLibSKSpriteNode ("bear1")`  
`   // create a spritenode with the first bear image`  
`   bear.Position = NSPoint (SpriteKitView.Width/2, SpriteKitView.Height / 2) // position it in the center`  
`   bear.Name = "bear" // give the sprite a name so we can find it later`  
` `     
`   WalkScene.ScaleMode = iOSLibSKScene.SKSceneScaleMode.FillProportional `   
`   // make sure nothing gets resized unproportionally`   
`   WalkScene.AddChild bear // and now let the bear appear on stage!`  
` `     
`   SpriteKitView.PresentScene WalkScene // and show the scene`  
  
At this point just a static sprite would appear. So let's add another method, call it "WalkingBear" and fill it with these lines:  
  
`   dim bear as iOSLibSKNode = WalkScene.ChildNode("bear") // retrieve our sprite`  
`   dim myanimation as  iOSLibSKAction = iOSLibSKAction.AnimateWithTextures _`  
`   (iOSLibSKTexture.TextureArray ("bear1", "bear2", "bear3", "bear4", "bear5", "bear6", "bear7", "bear8"), 0.1)`  
`   // install a texture animation which lets the image cycle through the textures, pausing 0.1 secs between each.`  
`   bear.RunActionWithKey iOSLibSKAction.RepeatAction (myanimation), "WalkingBear"`   
`   // put it in an endless repeat, run it and give it a name so we can find it later`  
  
Naming the scene isn't necessary for our simple project, but in case you want to extend it with more scenes you can check wich scene is currently running by addressing the SpriteKitView.scene.name property.  
If you try your project at this stage, a bear walking endlessly while sitting on the center of the screen would appear. So let's add a touch handler too.  
  
Create an event handler for the _TouchesEnded_ event of the view.  
  
Fill it with the following lines:  
  
` dim bear as iOSLibSKNode = me.scene.ChildNode("bear")`  
` if bear <> nil then // We don't need this check, we know we created a bear, but let's be a good programmer!`  
`   dim touch as ioslibSKtouch = ioslibSKtouch.MakeFromPtr (touchset.AllObjects.PtrAtIndex(0))`  
`   // There may be more than one touch event, but we talk the first.`  
`   dim location as NSPoint = touch.LocationInNode (WalkScene) // Where did the touch appear on the scene?`  
`   dim bearvelocity as double = ImageView1.Width / 3 // Lets say out bear needs 3 secs to cross the screen`  
`   dim movedifference as nspoint = location.VectorSubtract (bear.Position)`  
`   // Create a vector relative to our current position`  
`   dim distance as double = movedifference.Magnitude // And calculate its magnitude`  
`   dim duration as double = distance / bearvelocity // and how long it takes to go there.`  
`   dim direction as double = if (movedifference.x < 0, 1, -1) // Which direction should the bear head to?`  
`   Bear.XScale = abs (bear.XScale) * direction // mirror it accordingly`  
` `     
`   if bear.ActionForKey ("BearMoving") <> nil then bear.RemoveActionForKey("BearMoving")`  
`   // If the bear was already moving, stop it!`      
`   if bear.ActionForKey ("WalkingBear") = NIL then WalkingBear`  
`   // If the bear had reached a point and paused, we removed the animation. So let's create a new one.`  
`   dim moveaction as iOSLibSKAction = iOSLibSKAction.MoveTo (location, duration)`   
`   // Make the bear move to the new location with the correct speed.`      
`   dim block as new iOSBlock (AddressOf moveended)// Will define this in a minute!`  
`   dim doneaction as iOSLibSKAction = iOSLibSKAction.RunBlock (block) // Create an action that calls this block`  
`   dim moveactionWithdone as iOSLibSKAction = iOSLibSKAction.Sequence (moveaction, doneaction) // Chain them`  
`   bear.RunActionWithKey (moveactionWithdone, "BearMoving") // and call them`  
` end if`  
  
What about the block? There is no "stopanmimations" animation, so we have to create one ourselves. That's the last thing to do:  
  
Create a new method "MoveEnded" and fill it with these lines:  
  
`  dim bear as iOSLibSKNode = WalkScene.ChildNode("bear") // retrieve our sprite`  
`  bear.RemoveActionForKey "WalkingBear" // Stop the animation`  
  
That's all! Give it a try!
  