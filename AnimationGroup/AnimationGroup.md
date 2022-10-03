An AnimationGroup is how various animations are actually applied to a region; this is how different behaviors can be run in sequence or in parallel with each other, automatically. When you pause an AnimationGroup, it tracks which of its child animations were playing and how far advanced they were, and resumes them from that point.

An Animation in a group has an order from 1 to 100, which determines when it plays; once all animations with order 1 have completed, including any delays, the AnimationGroup starts all animations with order 2.

An AnimationGroup can also be set to loop, either repeating from the beginning or playing backward back to the beginning. An AnimationGroup has an OnLoop handler that allows you to call your own code back whenever a loop completes. The :Finish() method stops the animation after the current loop has completed, rather than immediately.

## Defined Methods
* [animation = AnimationGroup:CreateAnimation("animationType" [, "name" [, "inheritsFrom"]])](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/CreateAnimation) - Creates an Animation as a child of this group
* [AnimationGroup:Finish()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/Finish) - Causes animations within the group to complete and stop
* [... = AnimationGroup:GetAnimations()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/GetAnimations) - Returns a list of animations belonging to the group
* [duration = AnimationGroup:GetDuration()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/GetDuration) - Returns the duration of a single loop cycle for the group, as determined by its child animations
* [AnimationGroup:GetIgnoreFramerateThrottle()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/GetIgnoreFramerateThrottle) - This function is not yet documented
* [loopState = AnimationGroup:GetLoopState()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/GetLoopState) - Returns the current loop state of the group
* [loopType = AnimationGroup:GetLooping()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/GetLooping) - Returns the looping behavior of the group
* [maxOrder = AnimationGroup:GetMaxOrder()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/GetMaxOrder) - Returns the highest order amongst the animations in the group
* [progress = AnimationGroup:GetProgress()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/GetProgress) - Returns the current state of the animation group's progress
* [done = AnimationGroup:IsDone()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/IsDone) - Returns whether the group has finished playing
* [AnimationGroup:IsForbidden()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/IsForbidden) - This function is not yet documented
* [paused = AnimationGroup:IsPaused()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/IsPaused) - Returns whether the group is paused
* [isPending = AnimationGroup:IsPendingFinish()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/IsPendingFinish) - Returns whether or not the animation group is pending finish
* [playing = AnimationGroup:IsPlaying()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/IsPlaying) - Returns whether the group is playing
* [AnimationGroup:IsSetToFinalAlpha()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/IsSetToFinalAlpha) - This function is not yet documented
* [AnimationGroup:Pause()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/Pause) - Pauses animation of the group
* [AnimationGroup:Play()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/Play) - Starts animating the group
* [AnimationGroup:SetIgnoreFramerateThrottle()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/SetIgnoreFramerateThrottle) - This function is not yet documented
* [AnimationGroup:SetLooping("loopType")](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/SetLooping) - Sets the looping behavior of the group
* [AnimationGroup:SetToFinalAlpha()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/SetToFinalAlpha) - This function is not yet documented
* [AnimationGroup:Stop()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/AnimationGroup/Stop) - Stops animation of the group
## Inherited Methods
* [name = AnimationGroup:GetName()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/UIObject/GetName) - Returns the widget object's name
* [type = AnimationGroup:GetObjectType()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/UIObject/GetObjectType) - Returns the object's widget type
* [parent = AnimationGroup:GetParent()](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/ParentedObject/GetParent) - Returns the object's parent object
* [handler = AnimationGroup:GetScript("scriptType")](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/ScriptObject/GetScript) - Returns the widget's handler function for a script
* [hasScript = AnimationGroup:HasScript("scriptType")](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/ScriptObject/HasScript) - Returns whether the widget supports a script handler
* [AnimationGroup:HookScript("scriptType", handler)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/ScriptObject/HookScript) - Securely hooks a script handler
* [isType = AnimationGroup:IsObjectType("type")](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/UIObject/IsObjectType) - Returns whether the object belongs to a given widget type
* [AnimationGroup:SetScript("scriptType", handler)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/widgets/ScriptObject/SetScript) - Sets the widget's handler function for a script
## Script Handlers
* [OnFinished(self, requested)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/scripts/OnFinished) - Run when the animation (or animation group) finishes animating
* [OnLoad(self)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/scripts/OnLoad) - Run when the frame is created
* [OnLoop(self, "loopState")](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/scripts/OnLoop) - Run when the animation group's loop state changes
* [OnPause(self)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/scripts/OnPause) - Run when the animation (or animation group) is paused
* [OnPlay(self)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/scripts/OnPlay) - Run when the animation (or animation group) begins to play
* [OnStop(self, requested)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/scripts/OnStop) - Run when the animation (or animation group) is stopped
* [OnUpdate(self, elapsed)](http://web.archive.org/web/20170822150326/http://wowprogramming.com/docs/scripts/OnUpdate) - Run each time the screen is drawn by the game engine