Animations are used to change presentations or other characteristics of a frame or other region over time. The Animation object will take over the work of calling code over time, or when it is done, and tracks how close the animation is to completion.

The Animation type doesn't create any visual effects by itself, but it does provide an OnUpdate handler that you can use to support specialized time-sensitive behaviors that aren't provided by the transformations descended from Animations. In addition to tracking the passage of time through an elapsed argument, you can query the animation's progress as a 0-1 fraction to determine how you should set your behavior.

You can also change how the elapsed time corresponds to the progress by changing the smoothing, which creates acceleration or deceleration, or by adding a delay to the beginning or end of the animation.

You can also use an Animation as a timer, by setting the Animation's OnFinished script to trigger a callback and setting the duration to the desired time.

## Defined Methods
* [duration = Animation:GetDuration()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetDuration) - Returns the time for the animation to progress from start to finish
* [elapsed = Animation:GetElapsed()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetElapsed) - Returns the amount of time since the animation began playing
* [delay = Animation:GetEndDelay()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetEndDelay) - Returns the amount of time the animation delays after finishing
* [order = Animation:GetOrder()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetOrder) - Returns the order of the animation within its parent group
* [progress = Animation:GetProgress()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetProgress) - Returns the progress of an animation, ignoring smoothing effects
* [region = Animation:GetRegionParent()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetRegionParent) - Returns the `Region` object on which the animation operates
* [progress = Animation:GetSmoothProgress()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetSmoothProgress) - Returns the progress of the animation (ignoring start and end delay)
* [smoothType = Animation:GetSmoothing()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetSmoothing) - Returns the smoothing type for the animation
* [delay = Animation:GetStartDelay()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/GetStartDelay) - Returns the amount of time the animation delays before its progress begins
* [delaying = Animation:IsDelaying()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/IsDelaying) - Returns whether the animation is currently in the middle of a start or end delay
* [done = Animation:IsDone()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/IsDone) - Returns whether the animation has finished playing
* [Animation:IsForbidden()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/IsForbidden) - This function is not yet documented
* [paused = Animation:IsPaused()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/IsPaused) - Returns whether the animation is currently paused
* [playing = Animation:IsPlaying()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/IsPlaying) - Returns whether the animation is currently playing
* [stopped = Animation:IsStopped()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/IsStopped) - Returns whether the animation is currently stopped
* [Animation:Pause()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/Pause) - Pauses the animation
* [Animation:Play()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/Play) - Plays the animation
* [Animation:SetChildKey(key)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetChildKey) - Sets the animation to manipulate a particular child member of its host frame
* [Animation:SetDuration(duration)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetDuration) - Sets the time for the animation to progress from start to finish
* [Animation:SetEndDelay(delay)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetEndDelay) - Sets the amount of time for the animation to delay after finishing
* [Animation:SetOrder(order)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetOrder) - Sets the order for the animation to play within its parent group
* [Animation:SetParent(animGroup) or Animation:SetParent("animGroupName")](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetParent) - Sets the parent for the animation
* [Animation:SetSmoothProgress()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetSmoothProgress) - This function is not yet documented
* [Animation:SetSmoothing("smoothType")](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetSmoothing) - Sets the smoothing type for the animation
* [Animation:SetStartDelay(delay)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetStartDelay) - Sets the amount of time for the animation to delay before its progress begins
* [Animation:SetTarget(region)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetTarget) - Sets the region affected by this animation
* [Animation:SetTargetKey(key)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/SetTargetKey) - Sets the animation to manipulate a particular child member of its target
* [Animation:Stop()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/Animation/Stop) - Stops the animation
## Inherited Methods
* [name = Animation:GetName()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/UIObject/GetName) - Returns the widget object's name
* [type = Animation:GetObjectType()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/UIObject/GetObjectType) - Returns the object's widget type
* [parent = Animation:GetParent()](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/ParentedObject/GetParent) - Returns the object's parent object
* [handler = Animation:GetScript("scriptType")](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/ScriptObject/GetScript) - Returns the widget's handler function for a script
* [hasScript = Animation:HasScript("scriptType")](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/ScriptObject/HasScript) - Returns whether the widget supports a script handler
* [Animation:HookScript("scriptType", handler)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/ScriptObject/HookScript) - Securely hooks a script handler
* [isType = Animation:IsObjectType("type")](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/UIObject/IsObjectType) - Returns whether the object belongs to a given widget type
* [Animation:SetScript("scriptType", handler)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/widgets/ScriptObject/SetScript) - Sets the widget's handler function for a script
## Script Handlers
* [OnFinished(self, requested)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/scripts/OnFinished) - Run when the animation (or animation group) finishes animating
* [OnLoad(self)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/scripts/OnLoad) - Run when the frame is created
* [OnPause(self)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/scripts/OnPause) - Run when the animation (or animation group) is paused
* [OnPlay(self)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/scripts/OnPlay) - Run when the animation (or animation group) begins to play
* [OnStop(self, requested)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/scripts/OnStop) - Run when the animation (or animation group) is stopped
* [OnUpdate(self, elapsed)](http://web.archive.org/web/20170827163829/http://wowprogramming.com/docs/scripts/OnUpdate) - Run each time the screen is drawn by the game engine