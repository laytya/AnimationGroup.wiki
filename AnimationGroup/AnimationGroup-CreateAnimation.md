
Creates an [Animation](https://github.com/laytya/AnimationGroup/wiki/Animation "UIOBJECT Animation") within the AnimationGroup.

```
animation = AnimationGroup:CreateAnimation("animationType" [, "name" [, "inheritsFrom"]])

```

## Arguments

`animationType` - Type of the animation to create, one of: [Animation](https://github.com/laytya/AnimationGroup/wiki/Animation "UIOBJECT Animation") (default), Translation, Rotation, Alpha, Scale, ControlPoints and Path  (`string`)

`name` - Desired global name that will be assigned as `_G[name]`, or nil to avoid creating a global reference (`string`)

`inheritsFrom` - Comma-separated list of names of XML animation templates to inherit from (`string`)

## Returns

`animation` - [Animation](https://github.com/laytya/AnimationGroup/wiki/Animation "UIOBJECT Animation") - The created animation widget.


## References

1.  [^](https://wowpedia.fandom.com/wiki/API_AnimationGroup_CreateAnimation#cite_ref-1) Chipzz 2018-12-10. WoWUIDev Discord, #irc-history.
