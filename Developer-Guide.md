This is a long guide for developers to create extensions or to contribute to the source code. I recommend you review the built-in index on the right side and select the section you are interested.

If you are making an extension to this mod, please consider putting in a PR. I will approve most requests as long as a.) the code is well-written and b.) you explain thoroughly what the PR is for. That said, you don't have to be a master to submit one!!!

I will assume you have a basic understanding of GLua or can use Google effectively. **This guide will not cover fundamental Lua or GLua concepts.**

# The Basics: What does what?
This is a quick reference for what I mean by various terms referenced in the code and this guide.

## Components
A component is an object attached to a bot with a few main functions: `:Think`, `:Initialize` and `:New`. Every tick (typically 5/sec), every bot's component's `:Think` function is called on itself. This allows for neat management of data. There is currently no officially supported way of creating this in a separate extension, but you probably won't ever need to.

Some built-in components are:
* `Locomotor` - An extremely important component that controls bot movement and all direct interaction with the game world.
* `ObstacleTracker` - A component that tracks the locations of breakable and non-breakable obstacles in the world.
* `Chatter` - A component specialized in managing chat messages sent thru bots. The `:On` function is particularly useful.
* `Inventory` - A component used in managing the bot's inventory, mostly automatically.
* `Memory` - Used in allowing bots to remember where they saw/heard something. While not always used, this is still crucial.
* `Morality` - Dictates when a bot should fight back against someone else. Particularly necessary for innocent roles.
* `Personality` - Gives the bots their own special "flavor." Impacts a large, large variety of things that I won't bother to list comprehensively here.

## Behaviors
A behavior is a node of the behavior tree with several key functions. If you are familiar with behavior trees, just know that these are a little special, and they are all designed to be interruptible by default. This can be disabled explicitly, but I wouldn't recommend it.
```lua
local BehaviorBase = {}
-- Return true/false if we can start working on this node (or continue if interruptible)
function BehaviorBase.Validate(bot) end
-- Return a STATUS enum for our next state
function BehaviorBase.OnStart(bot) end
-- Return a STATUS enum for our next state
function BehaviorBase.OnRunning(bot) end
-- This is mostly unused in the base code, but you may find it useful. Only called when ending successfully.
function BehaviorBase.OnSuccess(bot) end
-- This is mostly unused in the base code, but you may find it useful. Only called when ending successfully.
function BehaviorBase.OnFailure(bot) end
-- This is called every time the behavior exits (e.g., returns failure or success)
function BehaviorBase.OnEnd(bot) end
```

You may be wondering, "what is a 'status?' Running? What does that mean?" Here is how it's defined in the code:
```lua
local STATUS = {
    RUNNING = 1, -- We can call OnRunning next tick
    SUCCESS = 2, -- We are done, and can call OnSuccess and OnEnd
    FAILURE = 3, -- We failed, and can call OnFailed and OnEnd
}
```
In other words, if you return `RUNNING`, the bot will continue performing this behavior for the next tick until you return anything else, or your `Validate` check fails. If you return `SUCCESS`, the tree halts after running your code. On `FAILURE` (or a failed validate), the tree continues past your node as if you failed to validate.

## Behavior tree
This is a very basic data structure that is literally just a table of Behaviors. Here is an example as defined in the base code:
```lua
innocent = {
        b.ClearBreakables,
        b.AttackTarget,
        b.Defuse,
        b.InvestigateCorpse,
        b.FindWeapon,
        b.InvestigateNoise,
        b.UseHealthStation,
        b.Follow,
        b.Wander,
    }
```

A behavior tree will call the nodes from top-to-bottom until it reaches a `RUNNING` or `SUCCESS` return code.

# Language / Translations
TODO: write this

# Custom Behaviors
TODO: write this

# Custom Behavior Trees
TODO: write this

# Custom Role Support
TODO: write this

# Custom Buyables
TODO: write this