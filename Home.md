<strong>Florum Sporum</strong> modifies a lot of the spore blossom's behavior, so I've taken the liberty of collecting its features here on this page for easy reference. Enjoy!
***

### Growth and Fertilization
Spore blossoms can be found in lush caves at any 1 of 4 growth stages, indicated by their size and how open their petals are. Spore blossoms that are resting on moss blocks have a 10% chance of progressing to the next stage every time they receive a randomTick, and fertilizing them with bone meal increases one stage instantly. They will now only generate underneath moss blocks in order to naturally satisfy each of their growth requirements.

Fertilizing the final growth stage causes a duplicate spore blossom to drop as an item, similarly to tall flowers and pink petals. This makes them renewable.

![](https://github.com/axialeaa/FlorumSporum/assets/116074698/662fd4ce-5b93-4838-bba2-ea0b6c3e469d)
> A juvenile spore blossom resting on the ceiling of a lush cave.

Fertilizing the final growth stage causes a duplicate spore blossom to drop as an item, similarly to tall flowers and pink petals. This makes them renewable.

A spore blossom's growth stage is determined by its `age` integer blockstate property, stored from 0 -> 3.
***

### Touch Sensitivity
When any living entity collides with a spore blossom, it will cower by closing its petals. It will not open again until the entity leaves, by which point it will slowly unfurl and return to emitting spores.

![](https://github.com/axialeaa/FlorumSporum/assets/116074698/c0d92716-5807-41b2-b32c-c9262e8be523)
> A "recoiled" fully-grown spore blossom.

Spore blossom buds (`age=0`) are always closed and therefore won't react to entity collisions.

The degree to which a spore blossom's petals are open is determined by its `openness` blockstate property, which has 4 values:
- `[0] closed`
- `[1] ajar`
- `[2] partial`
- `[3] full`

The ordinal (shown in square brackets) cannot exceed the `age` property unless if by using the debug stick. In other words, a spore blossom with an `age` of 0 cannot open at all while a spore blossom with an `age` of 2 can open until the `openness` property is at `partial`.

Spore blossoms will stay open when powered by redstone.
***

### Placing and Breaking
Spore blossoms can now be placed on all 6 faces of a cube. Their bases will always anchor to the side of the block the player places them against, and their petals always point away from the base.

![](https://github.com/axialeaa/FlorumSporum/assets/116074698/5012c1b0-2966-426e-b4e3-237f43514374)
> 4 fully-grown spore blossoms placed in different orientations.

The facing direction is determined by the `facing` blockstate property, which has the normal 6 values of any other directional block: `up`, `down`, `north`, `east`, `south` and `west`.

Spore blossoms will now only drop as an item when broken at the final growth stage. This incentivizes strategy when looking to harvest them, as it's no longer as easy as picking up the first one noticed.
***

### Visuals
The concentration of spore particles emitted by a spore blossom depends on its `openness` value. Buds and recoiled spore blossoms will produce no particles at all. Spore "shower" particles can only be created from the stigmata of fully-grown, open, downward-facing spore blossoms.

Spore blossoms now shade like other plants: they no longer have ambient occlusion or directional lighting.

They will now also face up instead of down inside the inventory, in the hotbar, when dropped as an item and when held in the first person view setting. They will face away from the player when viewed in third person and away from the block a holding item frame is anchored to. This helps to better showcase it to new players and makes it more versatile for decoration.

![](https://github.com/axialeaa/FlorumSporum/assets/116074698/5db1e9ec-521b-4796-b435-24d22c750c7b)
> A player holding a spore blossom.