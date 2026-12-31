# UltimaV base mod total conversion
![](Images/TileSets/Ultima/Tiles/Citadel.png) Ultima V series **total conversion** mod ![](Images/TileSets/Ultima/Tiles/Citadel.png)

	Includes:
	  ✅ TileSet: UltimaV
	  ✅ UnitSet: UltimaV
	  ✅ Edges: UltimaV
	  ✅ Maps: Britannia Overworld
	  ✅ Skins: UltimaV, Minimal

# Newest updates

## Second battle showing fallen units

..and now perfected. Made a massive battle scenario to really test this out:

![](https://raw.githubusercontent.com/hackedpassword/Unciv-Assets/refs/heads/main/Images/Ultima%20V/Second%20battle.png)

Splats (red) remain for a few turns then gone, corpses linger forever or until disbanded.

Additionally, monster spawns have been kept under control, producing a much more reasonable field of enemies, and per class/type too. Prior, it was an onslaught!

Each form has an associated fallen sprite, currently split between `splat` for enemies and `corpse` for allies. The fallen can be persistent, or blink out after X turns.

With this update the fallen unit system is ready for building upon.

## True embarkment

Standing near a ship -> embark player to the ship -> sail around -> go to some shore -> disembark player. Ship remains at the ready.

Working version posted. Extraneous parts still present, behaviors to account for yet. Another stunning feature made functional in Unciv!

## Forms

I wanted the ability to utilize the 4 sprite sets of humans and monsters. Since there's no animation ability (or limited? docs say animation is possible..) I had an idea to allow the player to transform (via unique) their characters across that sprite set. This led to some exploration of unit transformation swap behaviors. For monsters this meant world spawns would use variations of sprites - by far increasing monster variation perception.

With party members, I got onboard the concept rather quickly, first because it was fun to switch character appearances. Then I began toying with having different attributes per "form". The gameplay element here cannot be understated, it's revolutionary. Here's a current setup of the Avatar (non committal):
```
Base form: Deft - can move after attacking, can set camp
2nd form: Power - +15 strength
3rd form: Medic - double healing
4th form: Slash - can attack twice
```
Swapping forms takes 0 movement so one can continuously swap. The trick is, what abilities address the situation at hand, noting actions take movement (M) points? Plus, an attack uses all M, once drained of M, this is the form held until next turn - the player has to consider the consequential effects of landing in a form... is there a debuff that makes them susceptible, vulnerable? In the above/current example, not a lot to consider, it's testing after all.

A character like the Bard has 3 forms of ranged attacks (crossbow!) and one form of melee. Each ranged attack balances range (R) against strength (S). For each R, less S. The final R form is called "sniper", is the weakest S, but with a 30% chance of +100 S, also requiring a Setup action.

The Ranger's 2nd form changes M=2 to M=3. In the same turn starting with a different form, M will be 2 across all forms, ending in 2nd form allows M to be 3 the next turn. If in that next turn the form is swapped without moving, M is now 2 and the buff is lost.

We're not limited to 4 forms. The Avatar currently has a 5th, "Avatar riding Magic carpet". The sprite changes to riding the magic carpet, attributes change - cannot attack, all tiles' M cost is 1, M = 5. There's a debuff for switching back to Avatar 1st form, -2 M, amounting to -1 for the swap action and -2 on the debuff, leaving 0 M. Land wisely!


## Moongate travel, **perfected**

![](https://raw.githubusercontent.com/hackedpassword/Unciv-Assets/refs/heads/main/Images/Ultima%20V/moongate%20travel.png)

We now have the ability to step into any moongate and transport directly to any other moongate, at any time, for any player.

How, especially if the map is unseen/blacked out at game start, and there's no tile targets? We're using several techniques at once. First, we need moongate destinations to appear. When the avatar steps into a moongate tile, we assign all moongate tiles on the map to this player, thus the tile control bubble seen. All moongate destinations then appear on the map in the black. Next, we enable a paradrop teleport for moongate tiles by granting the avatar an action (promotion). On the avatars' next turn, the player uses the teleport button, selects the destination moongate, blink! There we are!

There's a few additional mechanics to make this gameplay perfect. The player first has to set up a camp (found city equiv)). Enabling the teleport means we have to carry that ability over to the next turn because paradrop only works when movement is full. We have to lose the action when either stepping out of the tile, or completing the teleport. We don't want to allow bouncing to another destination upon teleport so the avatar has to leave the tile and return to teleport again. The teleport trigger unit ability is managed as to being available when expected, and gone when expected. The moongate tiles remain owned until another player steps onto one. Tile ownership is not a gameplay element here, a stark change from Unciv gameplay, but may find some use later.

We use a combination of triggers and target types to accomplish all this - unit, promotion, improvement, and terrainfeature. Currently only the avatar unit can do this so his friends get left behind, sorry guys lol! Will add this action to party members later.

## Playable game!

The Ultima base total conversion mod is in a state of being playable! Enemies spawn in the world, there's a few things to collect, couple party members to acquire. Very basic but it totally captures baseline the feel, demonstrating how the greater game will behave.

## Rivers

Rivers have been implemented - no, not tile-bordering rivers, full tile rivers per expected gameplay. Skiff skill is needed first which waterfalls provide. Step into a river, you convert to a skiff, or a wading sprite (this is fun). The hex grid nature of placement makes river land placement a designer consideration of if the unit sprite would appear on land or in water per the river terrainfeature position, so not simply a quick placement. We have to test also because sometimes it's not entirely apparent what the best river placement strategy is - should the tile be water or land?

## Friends

Visiting Iolo's hut enables gaining a bard party member. The villages around Britannia castle current enable gaining an adventurer party member. Since there's no "follow" unit ability the player will control each member individually. If they die, they're dead and gone. They don't have any purpose for the moment except to fight monsters.

## Other

In this first playable version, if the avatar dies, you don't get another so have to start over. Razing your primary camp loses the game. If a keep gets pillaged, you can't get its skill. None of these things are final gameplay, just how things are til gameplay catches up to them. Visibility is a focus, what blocks vis, what can be seen past. Because we have TF layers, and because setting vis height on a TF is apparently additive to the underlying base terrain, we exercise careful control of how vis is handled when blending TF's. A new TF "grasspatch" is being experimented with - it's been a nice visual upgrade to open fields and as a blending layer. Also experimenting with some decors like hill quads, where they can seem like some non-interfering rocks on a tile. Great around mountain areas thus far. Britannia castle grants 'magic carpet' but the unit sprite doesn't show the carpet riding sprite yet so it looks strange being over water and not embarking. Using 'in por' blink to teleport around the screen area is fun.

Overall this total conversion is coming along nicely!!!

# Graphics

Here are a couple of examples of recent mapdev snapshots. These aren't final.

![](https://raw.githubusercontent.com/hackedpassword/Unciv-Assets/refs/heads/main/Images/Ultima%20V/murky.png)


![](https://raw.githubusercontent.com/hackedpassword/Unciv-Assets/refs/heads/main/Images/Ultima%20V/basemod/west_of_dungeon_shame.png)

# Avatar Royale Ultima V

After the Avatar was thrown into the Red Gate for casting Vas Kal Corp ([Armageddon](https://wiki.ultimacodex.com/wiki/Armageddon)), having nothing else to do, Lord British turns to finding a way to undo an apocalypse. This research leads to the creation of the Mirror Moon Gate. In exchange for his existence, he steps through the silvery gate where he himself peers back from the other side, with apprehension yet compulsion to reach forth from his imprisoned dwelling to grab the reaching hand of this unknown incarnation of whom is obviously himself from another realm. The weary King of Nothing connects his grasp to his former abducted self, makes a final eye contact, where Lord British finds himself looking at himself in this ordinary mirror with a moment of oblivious disconnect, a feeling of resolved peace, though this only lasts a moment. As if gravity shifted like the wind to become omnidirectional, he stumbles backwards in a lost sense as if he just fell into..himself. Clarity washes over him, he understands. The message was received, his mind echoed "Do not put all ye faith in a single man for no virtue shall undo the sin of curiosity." He had only been in the room a short time, already contemplating summoning the great Avatar of victories past. An unseen flaw has become apparent. An Avatar is bound to eternally prove themselves and not be taken for granted! He begins the meditation ritual, with new purpose, to call upon all who would seek earning the glory of becoming the next Avatar! And in time to come, several Moongates across the Britannian landscape rise, from each, a figure emerges...

Now that's some high quality lore.

In this game, we leverage multiplayer mechanics of Civ V/Unciv gameplay to create a competitive adventure that incorporates a conceptual gaming experience following the gameplay of Ultima V. If you heard correctly, multiple avatars simultaneously quest, and potentially battle each other, to rescue Lord British. One could say the adventures' lead off is.. awkward. 

# Dev gets us there

It's all fun n games until someone opens a SDE. Fortunately, this is a modding project so the fun of creation is always front and center.

## How we do that

This project has been iterated upon extensively to pull capabilities from the Unciv engine never known. Several parallel U5 projects/mods have converged, aggregating the experience gained from each, and other mods pushing limits in every direction. This effort will continue throughout development, continuously raising the bar.

### Map:

Originally conceived as an experiment to see if a Britannia map overlaid on a 128² hex grid during a time where that map size was crumbling the ceiling of Unciv's performance capacity. Today, through many contributor optimizations, not only does the map run smoothly, the incorporation of 2 additional sub-layers of terrain entities impose no performances penalty, allowing the next generation of 2d visuals to properly succeed the original. Great care has gone into assessing an art direction with maximum fan appeal.

### Sprites:

PC U5 sprite set is the opener. Artistic boundaries applied include maintaining the 16 color palette, retaining original composition universally - with occasional progressive touches (Moongate for example casts a ground reflection). I developed the mod tech that allows projecting a square sprite world seamlessly into a hex grid canvas. A few sprite extensions have been added, for example Grasspatch, and combining several domestic entities with a shopkeeper sign. On the road map is including sprites from other Ultima's as part of game progression and gameplay.

### Edges and borders:

Concentrated effort has gone into representing land/water borders as the original game touted. The mod Ethereal Borders is integrated here to portray Shadowlord realm presence effects.

### Spells, items, inventory, etc:

Leveraging the Culture, Religion, Tech, Population, Promotion, and other systems we diverge perpendicularly by recreating the systems to fulfill U5 gameplay through Virtues, Magic, Levels, etc.

### Interface:

Reskinning Unciv is rarely done, here we will replicate the style of the PC / Apple 2e interface. The tech of this project component is in place. Any screenshots seen atm will show a broken mix of Minimal and UltimaV skinning where the latter has very little work done outside of modding the map editor UI (which is awesome in itself). Interested ontributors may certainly lend a needed hand! Styles of other legacy platforms (Amiga crew I hear your call), the style isn't limited to the PC or Apple 2e, this is both style guidance and what I know. If a new proper style emerged as some genetic offspring of several platform UI's, so be it if it fits the intent.



## Some quick dev thoughts

Since the eventual gameplay will be quite different from Civ-style, all legacy resources have been ejected. Every available Unciv game mechanic will have a new role, including promotions and policies for example. CoeHarMod makes use of this type of modded system, to conceptualize the vision here.

Ongoing mapdev work continues to produce new and fun modding techniques that can be harnessed in the Unciv modding ecosystem. A few are downright amusing in their application.

Extensive use of terrain Decor and Details brings forth a natural landscape cartography with stunning details.

![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/editor/menu/spacer01rgb.png)


# Updates

## New terrain sub-type: details

This sub-type, another decor, adds the final aesthetic touch to the map. Currently two groups, hill and sand. May make another for vegetation, however these groups keep it simple and lean. Was satisfied to find symbols to easily identify each corner.

![](https://raw.githubusercontent.com/hackedpassword/Unciv-Assets/refs/heads/main/Images/Ultima%20V/terrain%20details.png)

## New editor tech: Tile mesh overlays via Rivers

Why? Two reasons - in this mod, rivers are planned to be merged into new base terrain with river attributes thus no built-in rivers, and, rivers can be added later or last in map dev.

Most Unciv players will believe their map is on a hex grid, the truth being it's actually big square sprites with a staggered layout. Ultima mod gives the appearance of an 8-bit square layout via some sprite tricks. These tricks are confusing to regular Unciv players and modders, creating some aesthetic friction. So, for design and for clarity purposes, we can peel back the magic and see that Britannia map still exists in the hex grid realm of normal Unciv, we can see the magic of square tile design, and we can see full sized sprite tiles. These meshes can be added and deleted without impacting terrainFeatures, improvements, etc, by imposing itself as a fake river entity.

Any mod can use this tech, likely then reverting to "normal" rivers before publishing their map.

![](https://raw.githubusercontent.com/hackedpassword/Unciv-Assets/e6eb6f5a5703675a6a688d34b4619eeaf2fc5615/Images/Ultima%20V/editor_mesh.png)

The above looks very busy, but that is only to visually describe what the technique looks like using different meshes side-by-side. You can see the hex interpretation that's normal to Unciv, the square sprite design, and finally how square texture placement is offset to synthesize the familiar hex grid.

What should stand out: when I've noted that the Britannia map is fully playable in normal Unciv, seen here via hex mesh visibility, is _why_ that statement is rational.

### How is this useful?

The map detail produced by terrain decors can easily create inherent challenges in map dev. I routinely find myself re-determining hex positioning to lay down the appropriate square-aligned sprite. A few mesh sprites can now visually solve this issue, also addressing the other issue of having to wipe out the entire tile terrainfeature stack upon placement error by making less errors due to mesh reference points.


## Map detailing progress - bgcolor made moddable

Load it up yourself to see mapping artistic capabilities on a whole new level. "Unciv can do that?!"

A requirement for technical visuals has been to change the root background color. This has been notoriously impossible to change, until now. Another Madmapper(tm) modhack. See:

![](https://raw.githubusercontent.com/hackedpassword/Unciv-Assets/refs/heads/main/Images/Ultima%20V/basemod/black_background.png)

The background is black!

To avoid overlap artifacts, base terrain is being re-shaped (you have to click it to see the alpha punchout):

![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/Grassland.png)

The issue becomes the alpha punchout exposes the base background color. For Ultima, our base background is black, not Unciv's dark blue. By changing the background color, we can use alpha exposures without artifacts.

Peruse [jsons/Skins/](jsons/Skins/) to see how this was accomplished.

## Let's Pique

Want to see something unusual? Assets leverage Unicode symbols. "picture worth 1000 words", so using symbols, long asset names have been reduced to 2-4 self-describing symbols.

To see this in action, check out this example of [the rivers asset scheme](https://github.com/hackedpassword/UltimaV-base/tree/main/Images/TileSets/Ultima/Tiles/rivers). Also look at the tables below. Asset entity blocks are in [jsons/Terrains.json](jsons/Terrains.json) for perusal.

![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%9A.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%97.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%96%84.png)<br>![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%97.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%95%91.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/Waterfall.png)<br>![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/bridge/%E2%AE%9D%20%5D%5B.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%A9.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%CB%AD.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%A6.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%8B%97%E2%96%A8.png)<br>![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/path/%E2%95%91.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/Academy.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/Mountain.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%9A.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%97.png)<br>![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%9A.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%CB%AD.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%97%E2%95%9A%20%E2%AE%9F.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%80%97.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/bridges/%E2%AE%9F%20%E2%8E%B6.png)![](https://raw.githubusercontent.com/hackedpassword/UltimaV-base/refs/heads/main/Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%9D.png)


## Symbol rendering in browsers (vs in-game)

Unicode can be stressful on various apps and platforms. The glyph maps below render as follows:

| Android | Chrome | Firefox | Edge | Ghostery |
| --- | --- | --- | --- | --- |
| Renders |   |   |   |   |
| Doesn't |   | X | X |   |
| Partial | X |   |   | X |

| Windows | Chrome | Firefox | Edge | cmd | powershell | explorer | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Renders |  |  |  |  | | | | |
| Doesn't |  |  |  |  | | | | |
| Partial |  |  |  |  | | | | |



## River glyph map

|     |     |     |      |     |     |     |     |
| :-: | :-: | :-: | :--: | :-: | :-: | :-: | :-: |
|  ║  | ⮝ ╚ | ⮟ ╚ | ⮝ ⋗▨ | ⮝ ╠ | ⮝ ╦ | ⮝ ▀ | ⮝ ⩓ |
| ⮝ ˭ | ⮝ ╝ | ⮟ ╝ | ⮟ ⋗▨ | ⮝ ╣ | ⮝ ╩ | ⮟ ▄ | ⮝ ⩔ |
| ⮟ ‗ | ⮝ ╔ | ⮟ ╔ | ⮝ ▨⋖ | ⮟ ╠ | ⮟ ╦ |     | ⮟ ⩓ |
|     | ⮝ ╗ | ⮟ ╗ | ⮟ ▨⋖ | ⮟ ╣ | ⮟ ╩ |     | ⮟ ⩔ |

|                                                                                                                                                    |                                                                                                                                                    |                                                                                                                                                    |                                                                                                                                                              |                                                                                                                                                    |                                                                                                                                                    |                                                                                                                                                    |                                                                                                                                                    |
| :------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------: |
|        ![║](Images/TileSets/Ultima/Tiles/river/%E2%95%91.png)        | ![⮝ ╚](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%9A.png) | ![⮟ ╚](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%9A.png) | ![⮝ ⋗▨](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%8B%97%E2%96%A8.png) | ![⮝ ╠](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%A0.png) | ![⮝ ╦](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%A6.png) | ![⮝ ▀](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%96%80.png) | ![⮝ ⩓](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%A9%93.png) |
|   ![⮝ ˭](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%CB%AD.png)  | ![⮝ ╝](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%9D.png) | ![⮟ ╝](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%9D.png) | ![⮟ ⋗▨](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%8B%97%E2%96%A8.png) | ![⮝ ╣](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%A3.png) | ![⮝ ╩](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%A9.png) | ![⮟ ▄](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%96%84.png) | ![⮝ ⩔](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%A9%94.png) |
| ![⮟ ‗](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%80%97.png) | ![⮝ ╔](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%94.png) | ![⮟ ╔](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%94.png) | ![⮝ ▨⋖](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%96%A8%E2%8B%96.png) | ![⮟ ╠](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%A0.png) | ![⮟ ╦](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%A6.png) |                                                                                                                                                    | ![⮟ ⩓](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%A9%93.png) |
|                                                                                                                                                    | ![⮝ ╗](Images/TileSets/Ultima/Tiles/river/%E2%AE%9D%20%E2%95%97.png) | ![⮟ ╗](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%97.png) | ![⮟ ▨⋖](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%96%A8%E2%8B%96.png) | ![⮟ ╣](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%A3.png) | ![⮟ ╩](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%95%A9.png) |                                                                                                                                                    | ![⮟ ⩔](Images/TileSets/Ultima/Tiles/river/%E2%AE%9F%20%E2%A9%94.png) |



## Path and bridge glyph map

| | | | | | |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ║ | ⮝ ╝ | ⮟ ╝ | ⮝ ╗╚ ⮟ | ⮝ ╦ | ⮝ ][ |
| ⮝ ˭ | ⮝ ╚ | ⮟ ╚ | ⮟ ╝╔ ⮝ | ⮟ ╩ | ⮝ ⎶ |
| ⮟ ‗ | ⮝ ╔ | ⮟ ╔ | | | ⮟ ][ |
| | ⮝ ╗ | ⮟ ╗ | | | ⮟ ⎶ |

| | | | | | |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ![║](Images/TileSets/Ultima/Tiles/path/%E2%95%91.png) | ![⮝ ╝](Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%9D.png) | ![⮟ ╝](Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%9D.png) | ![⮝ ╗╚ ⮟](Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%97%E2%95%9A%20%E2%AE%9F.png) | ![⮝ ╦](Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%A6.png) | ![⮝ \]\[](Images/TileSets/Ultima/Tiles/bridge/%E2%AE%9D%20%5D%5B.png) |
| ![⮝ ˭](Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%CB%AD.png) | ![⮝ ╚](Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%9A.png) | ![⮟ ╚](Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%9A.png) | ![⮟ ╝╔ ⮝](Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%9D%E2%95%94%20%E2%AE%9D.png) | ![⮟ ╩](Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%A9.png) | ![⮝ ⎶](Images/TileSets/Ultima/Tiles/bridge/%E2%AE%9D%20%E2%8E%B6.png) |
| ![⮟ ‗](Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%80%97.png) | ![⮝ ╔](Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%94.png) | ![⮟ ╔](Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%94.png) | | | ![⮟ \]\[](Images/TileSets/Ultima/Tiles/bridge/%E2%AE%9F%20%5D%5B.png) |
| | ![⮝ ╗](Images/TileSets/Ultima/Tiles/path/%E2%AE%9D%20%E2%95%97.png) | ![⮟ ╗](Images/TileSets/Ultima/Tiles/path/%E2%AE%9F%20%E2%95%97.png) | | | ![⮟ ⎶](Images/TileSets/Ultima/Tiles/bridge/%E2%AE%9F%20%E2%8E%B6.png) |
