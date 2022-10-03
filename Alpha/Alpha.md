Alpha is a type of animation that automatically changes the transparency level of its attached region as it progresses. You can set the degree by which it will change the alpha as a fraction; for instance, a change of -1 will fade out a region completely.

## Defined Methods
* [change = Alpha:GetChange()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Alpha/GetChange) - Returns the animation's amount of alpha (opacity) change
* [Alpha:GetFromAlpha()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Alpha/GetFromAlpha) - This function is not yet documented
* [Alpha:GetToAlpha()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Alpha/GetToAlpha) - This function is not yet documented
* [Alpha:SetChange(change)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Alpha/SetChange) - Sets the animation's amount of alpha (opacity) change
* [Alpha:SetFromAlpha()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Alpha/SetFromAlpha) - This function is not yet documented
* [Alpha:SetToAlpha()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Alpha/SetToAlpha) - This function is not yet documented
## Inherited Methods
* [duration = Alpha:GetDuration()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetDuration) - Returns the time for the animation to progress from start to finish
* [elapsed = Alpha:GetElapsed()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetElapsed) - Returns the amount of time since the animation began playing
* [delay = Alpha:GetEndDelay()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetEndDelay) - Returns the amount of time the animation delays after finishing
* [name = Alpha:GetName()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/UIObject/GetName) - Returns the widget object's name
* [type = Alpha:GetObjectType()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/UIObject/GetObjectType) - Returns the object's widget type
* [order = Alpha:GetOrder()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetOrder) - Returns the order of the animation within its parent group
* [parent = Alpha:GetParent()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/ParentedObject/GetParent) - Returns the object's parent object
* [progress = Alpha:GetProgress()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetProgress) - Returns the progress of an animation, ignoring smoothing effects
* [region = Alpha:GetRegionParent()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetRegionParent) - Returns the `Region` object on which the animation operates
* [handler = Alpha:GetScript("scriptType")](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/ScriptObject/GetScript) - Returns the widget's handler function for a script
* [progress = Alpha:GetSmoothProgress()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetSmoothProgress) - Returns the progress of the animation (ignoring start and end delay)
* [smoothType = Alpha:GetSmoothing()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetSmoothing) - Returns the smoothing type for the animation
* [delay = Alpha:GetStartDelay()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/GetStartDelay) - Returns the amount of time the animation delays before its progress begins
* [hasScript = Alpha:HasScript("scriptType")](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/ScriptObject/HasScript) - Returns whether the widget supports a script handler
* [Alpha:HookScript("scriptType", handler)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/ScriptObject/HookScript) - Securely hooks a script handler
* [delaying = Alpha:IsDelaying()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/IsDelaying) - Returns whether the animation is currently in the middle of a start or end delay
* [done = Alpha:IsDone()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/IsDone) - Returns whether the animation has finished playing
* [Alpha:IsForbidden()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/IsForbidden) - This function is not yet documented
* [isType = Alpha:IsObjectType("type")](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/UIObject/IsObjectType) - Returns whether the object belongs to a given widget type
* [paused = Alpha:IsPaused()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/IsPaused) - Returns whether the animation is currently paused
* [playing = Alpha:IsPlaying()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/IsPlaying) - Returns whether the animation is currently playing
* [stopped = Alpha:IsStopped()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/IsStopped) - Returns whether the animation is currently stopped
* [Alpha:Pause()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/Pause) - Pauses the animation
* [Alpha:Play()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/Play) - Plays the animation
* [Alpha:SetChildKey(key)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetChildKey) - Sets the animation to manipulate a particular child member of its host frame
* [Alpha:SetDuration(duration)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetDuration) - Sets the time for the animation to progress from start to finish
* [Alpha:SetEndDelay(delay)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetEndDelay) - Sets the amount of time for the animation to delay after finishing
* [Alpha:SetOrder(order)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetOrder) - Sets the order for the animation to play within its parent group
* [Alpha:SetParent(animGroup) or Alpha:SetParent("animGroupName")](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetParent) - Sets the parent for the animation
* [Alpha:SetScript("scriptType", handler)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/ScriptObject/SetScript) - Sets the widget's handler function for a script
* [Alpha:SetSmoothProgress()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetSmoothProgress) - This function is not yet documented
* [Alpha:SetSmoothing("smoothType")](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetSmoothing) - Sets the smoothing type for the animation
* [Alpha:SetStartDelay(delay)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetStartDelay) - Sets the amount of time for the animation to delay before its progress begins
* [Alpha:SetTarget(region)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetTarget) - Sets the region affected by this animation
* [Alpha:SetTargetKey(key)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/SetTargetKey) - Sets the animation to manipulate a particular child member of its target
* [Alpha:Stop()](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/widgets/Animation/Stop) - Stops the animation
## Script Handlers
* [OnFinished(self, requested)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/scripts/OnFinished) - Run when the animation (or animation group) finishes animating
* [OnLoad(self)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/scripts/OnLoad) - Run when the frame is created
* [OnPause(self)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/scripts/OnPause) - Run when the animation (or animation group) is paused
* [OnPlay(self)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/scripts/OnPlay) - Run when the animation (or animation group) begins to play
* [OnStop(self, requested)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/scripts/OnStop) - Run when the animation (or animation group) is stopped
* [OnUpdate(self, elapsed)](http://web.archive.org/web/20170822181400/http://wowprogramming.com/docs/scripts/OnUpdate) - Run each time the screen is drawn by the game engine