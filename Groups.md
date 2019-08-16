Here you can find some information about Groups, and how they are used in conjunction with Behaviors. In order to understand Groups, however, it is important to consider *(i) how collective behaviors can be manifested* and *(ii) what are scenarios where groups can be used with behaviors*. It is important that you have a basic comprehension of how the behavior system works (especially the concept of behavior trees and associated states); if you didn't do it yet, please see [this link](High-Level-Overview).

## Coordinated behaviors

There are different ways to look at collective behaviors, but in a general manner, we can classify it from the _coordination_ perspective. Collective (_group_) behavior can be either **actively coordinated**, or it can **emerge** from the actions of its members. As an illustration, we can consider the difference between group movement patterns: _flocking_ is something that can emerge from the individual behaviors of each of the group members, driven by the necessity of being close enough of their neighbors or moving towards the same direction they are moving. Emerging behavior can be _active_ or _passive_, depending on the interaction between the group members. Flocking does not require any form of interaction between the creatures: each group member perceives its neighbors and takes the appropriate action (getting closer or further). This can be seen as passive emergent behavior. An example of active emergent behavior would be a stock market operated by multiple entities: while each entity has its own set of goals and can make their own decisions (coordinated or not), the market behavior emerges without any coordination, as a result of the decisions taken by the entities. 

Active coordination can be _centralized_ or _decentralized_. Following a leader is an example of centralized coordination since the decision process is held by a single entity. This entity can be a part of the group (the alpha wolf in a wolf pack) or it can be an external entity, not taking part in the actions resulting from the decision process (a general can order the dislocation of troops without having to leave the HQ). Decentralized decision processes, on the other hand, take into account multiple group members - there is not a central coordinator role. If all members of a group vote on their destination (considering an entirely democratic process), the destination selection can be seen as a decentralized coordination mechanism. 

From the game perspective - and taking this dimension into consideration - ideally, we want to be able to implement:

* Passive emergent group behavior (mainly for movement)
* Decentralized coordination
* Centralized coordination, considering a member of the group
* Centralized coordination, considering a member external to the group


## Scenarios

Let us consider three different scenarios where an entity joins a group:

* Scenario 1: Entities that join a group receive the same behavior mechanism, regardless of state. This can be illustrated by a situation where an NPC joins a group and just sits idly. In this case, there's no need for it to be coordinated with the other group members - it's enough that they are behaving _similarly_. That means all entities possess the same behavior tree, but they act independently from each other. We will refer to this kind of group as an *autonomous collective*.

* Scenario 2: Entities that join a group receive the same behavior mechanism, and they have to be _somewhat_ coordinated. Let's say that a group of deers gets startled by some reason; the behavior description may require that all deers have their speed multiplier increased at the same time. Observe that doesn't mean changing the behavior (or the behavior tree), but rather assigning the same _behavior change_ to all entities within a group. We will refer to this kind of group as a *coordinated autonomous collective*.

* Scenario 3: Entities that join a group receive the same behavior tree, and they _must_ act the same way. This can be illustrated by behavior changes that depend on a probability. Suppose that there's a behavior change that is bound to a probability roll of 50%. That means all entities in the group will go through the probability roll, but each with its own - so some of the entities within the group will change their behavior, and some won't. In scenario 3, however, there will be only one probability roll, and all entities in the group will behave as one. We will refer to this kind of group as a *hive*.

Different scenarios are usually related to different group behavior patterns. From the system perspective, emergent and decentralized coordination require only that the entities belong to the same group (autonomous collective). At the same time, centralized coordination can require either a coordinated autonomous collective (for reactions to events external to the group) or a hive (some cases involving follow-the-leader behaviors). 

## Implementation

In Terasology, the group structure is implemented in a manner that it can cover all three scenarios described above.

### Assets

Similarly to behaviors, a group is described by JSON-like files (`.group`) are located in the `assets/groups` folder of each module:

[[images/Groups/groups-tree-folder.png]]

A `.group` file describes the characteristics of a group as:

- `groupLabel`: the unique group identifier.
- `needsHive`: flags the need for a _hivemind_ structure (when group members need to behave in unison, like in Scenario 3 described above).
- `behavior`: the name of the behavior tree used by the group (trees from other modules can be used as long as they are listed as dependencies).

This structure is represented within the file as:

```yaml
{
  "groupLabel": "<group-label>",
  "needsHive": "<boolean>",
  "behavior": "<module:behavior>"
}
```

### Components

There are two main components used by Groups: `GroupTag` and `GroupMind`. The `GroupTag` component is used to identify an entity as part of a labeled group. It can be inserted in an entity's prefab file, so that every time an instance of that entity is spawned in the game it will already be marked as belonging to the same group: 

```yaml
"GroupTag" : {
     "groups" : [ "<group-label>" ]
   }
```

Observe that the `groups` component field is an array. This is because the same entity can belong to many groups at the same level; the logic behind how the behavior inherited from each groups will be enforced is handled at the system level.

This component possesses two other fields, meant to be used in specific scenarios: `backupBT`, which stores an instance of a behavior tree object, and `backupRunningState`, which stores a behavior tree interpreter associated with `backupBT`. Please check the Usage section below to see how they are meant to be used.

The `GroupMind` component complements `GroupTag` in cases where there's the need of an unison behavior by all entities belonging to a group (please see Scenario 3 above). It possesses three distinct fields:

- `groupLabel`: the unique group identifier with which the component will be associated.
- `behavior`: the name of the behavior tree used by the group (trees from other modules can be used as long as they are listed as dependencies).
- `groupMembers`: a set containing the identifiers for each of the entities belonging to the group. 

This last field exists because in scenarios that require `GroupMind`, there is a super-entity that manages all of the other entities within the group (this is better exemplified in the Usages section below).

### Collective Behavior System 

Establishing an unison behavior also requires that the behavior trees of all entities within the group have not only the same behavior tree, but the same behavior state at all times. For this reason, the `CollectiveBehaviorSystem` was implemented in the core package. It allows the use of a `CollectiveInterpreter` that processes all the behavior trees at the same time, assuring that all entities from a group will have the same state at all times.   

## Usage

Using the group components in Terasology means identifying which of the three scenarios described above is appropriate to your case, and applying the correspondent usage patterns - which are:

- Scenario 1: in this case, entities belonging to a group only need to be identified as so. Assigning a different behavior tree to all entities is not necessarily required. The group entities will then only use the `GroupTag` component, which will be updated whenever they join or leave a different group.

- Scenario 2: in this case entities belonging to a group need to possess the same behavior tree, regardless of the reasons. The group entities will still only use the `GroupTag` component. However, when an entity joings a group, it might be necessary to preserve its original behavior tree and associated state. In that case, both are saved into the appropriate `GroupTag` fields (`backupBT` and `backupRunningState`, respectively).

- Scenario 3: in this case entities belonging to a group need to behave in unison. This can be achieved by electing a leader within the group, or by creating an invisible super-entity that will determine the group behavior. Regardless of how it is created, the leader or super-entity will need the `GroupMind` component. 

A complete example of usage for each of the cases can be found in the [WildAnimalMadness](https://github.com/Terasology/WildAnimalsMadness/) module, which was specifically build as a showcase for the scenarios described above.