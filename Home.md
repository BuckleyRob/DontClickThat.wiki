Welcome to the DontClickThat wiki!

Tech {
name: <name>,
status: locked/unlocked,
cost: {resource:quantity,resource:quantity},
prerequesite: {Tech, Tech, Tech},
whenUnlocked : function(){
    //do something, add a resource, display message, check endGame, etc
    }
}


What we are trying to achieve in this project?
- Build a working Tech-Tree structure: Where you must spend resources to upgrade down specific paths
- - Tech should unlock other things that were not available before such as new resources, etc.
- Gather resources (active/passive) -> Transform resources (active/passive) -> Unlock technologies
- Goal for player is to unlock the last tech/specific tech.

Resources
Technology
