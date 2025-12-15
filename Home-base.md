# Update 1 - Assembly

I wasn't really sure how much of an undertaking the foundry-fe2 project would be, and after a couple of weeks I'm happy to say that it is...doable.  Partially done, even!  The question of "How much left to go" is a complicated one - as the Archon Empire learned, perfection is not the healthiest goal to strive for so I'm trying to create something that allows for core playability with as much automation as is easily feasible.  Which is to say, comprehensive character sheets and the ability to run core combat and out-of-combat challenges.  Many modifiers will have to be applied manually, but once you set the modifiers the system should take care of the math and provide easy-to-read outcomes in the log.

Here is the current list of things I think I want (and can do) before a public playtesting release:
* **Spaceship combat**
    * **Phase 1/Phase 2 automatic initiative**
* **Inventory tracking at the personal & spaceship level**  Drop & drop functionality to determine what is equipped, what is carried, what is on the ship, and what will you leave behind if you have to run screaming to your ship because a rampaging mechonid is on your heels.  Includes all trade good types (money, loot, freight).
* **Multiple munitions spend** Right now spending munitions is a true/false checkbox, changing this to support spending more than one munition per attack roll is pretty feasible.
* **Henchmen/troop/companion support** This is the big one.  There is a way to mostly fake it using multiple NPC entries (one for each body, and another for the entity as a whole) and hidden tokens, but I want to see if I can do the more elegant thing where adding the NPC to the scene spawns the correct number (Body) of tokens and everything automagically links back to the composite entity.  This is such a great feature of the Fragged Empire system, and I want to do it justice.
* **Special FX support via Sequencer** This one will depend entirely on how easy it turns out to be to add some pew-pew on a per-weapon basis.
* **Traits** This is a complicated topic, so see below.

Depending upon productivity and outside factors, I think I can have this done in time for a playtest session or two in December.  Another round of bugfixing after playtest, and I think there could be a 1.0 release in early January.

## Updates to v1

Let's assume the All-Being is benevolent and the system works.  Then it's a matter of where to go from there, and how fast.  I know what I'm targeting for v2 (see below), so it's mostly a matter of what is worth doing incrementally.  Here the answer is fairly simple...

### Traits

There are, according to rough count, over a hundred distinct traits in Fragged Empire 2E.  Each one changes the game in some small way, and in a perfect (there is that word again) world I'd like it to be as simple as dragging & dropping the desired trait onto your character/NPC/weapon/outfit/spaceship and everything updates automagically.  I actually think this is fairly feasible!  It's just a matter of what order to march through the giant trait list in.

My first inclination is to follow how things are built in game - core traits first, then variants, then modifications.  Starting with PCs, then outfits, then it's a toss-up between weapons & NPCs.  I'm going to track what traits are implemented versus pending [here](https://github.com/jkknorr/foundry-fe2/wiki/Traits).

## Version 2 - Technical Debt Strikes Back

If you run the foundry-fe2 module with developer mode enabled, you'll see a bunch of warnings about using deprecated features.  Primarily the {{select}} Handlebar helper and the use of ApplicationV1.  The main goal with v2 of the system will be to pay down the remaining technical debt so that this system is forward compatible with Foundry v14.

This one has me a little scared because I know ApplicationV2 brings a ton of changes under the hood to how Foundry works, but either it gets done or foundry-fe2 stops working in a couple of updates.  I think it's doable, but I'll have a lot of learning to do.

# Update 2 - Shakedown

This past weekend saw a very successful playtest of the current state of foundry-fe2, and encourages me that the first release is fast approaching.  There were a small number of genuine bugs found which I want to resolve before launch, and a longer list of improvements that became more apparent when actually running the game than just testing on my own.

So the plan is once the actual bugs are handled, which I think shouldn't take too long, I will figure out how the release process works and post something that can be downloaded & used via URL.  Sometime after that will come a listing in the Foundry package catalog.  If conditions are favorable, it can be done this week.  If not, due to holiday travel it will have to wait until early January.

I can't wait to put something in the hands of the Fragged Empire/Foundry community, even barebones as 1.0 will be!