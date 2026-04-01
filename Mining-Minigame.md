# ABOUT

![debug1](https://github.com/user-attachments/assets/d516a004-e5bb-4a3e-a28c-91a5a011d3ce)
![debug2](https://github.com/user-attachments/assets/1a62e273-d9ae-4a60-b345-cddb730217bb)
![pokeemerald-0](https://github.com/user-attachments/assets/26cb77e3-4c18-4092-a74c-e5894a84887f)
![pokeemerald-1](https://github.com/user-attachments/assets/7c02df60-d65a-4d4a-a8fa-8b9c18a9be59)

The mining minigame from the generation four Pokemon games recreated in Pokemon Emerald using the power of decompilation!
Me ([vol](https://github.com/volromhacking)) worked on this for an eternity. **[psf](https://github.com/pkmnsnfrn)** later joined development.

## Credits:
- [vol](https://github.com/volromhacking) (direct contribution)
- [psf](https://github.com/pkmnsnfrn) (direct contribution)
- [skeli](https://github.com/Skeli789) (indirect contribtion)
- sbird (indirect contribution)
> [!TIP]
> If I forgot someone in the credits list, just create an issue on this repository!

## Docs & Tutorials
- [how to open it in game](https://github.com/volromhacking/pokeemerald-expansion/wiki/Mining-Minigame#how-to-open-it-in-game)
- [flags](https://github.com/volromhacking/pokeemerald-expansion/wiki/Mining-Minigame#flags)
- [debug](https://github.com/volromhacking/pokeemerald-expansion/wiki/Mining-Minigame#debug)
- [dev notes](https://github.com/volromhacking/pokeemerald-expansion/wiki/Mining-Minigame#dev-notes)
- [adding new items](https://github.com/volromhacking/pokeemerald-expansion/wiki/Mining-Minigame#adding-new-items)
- [deleting items](https://github.com/volromhacking/pokeemerald-expansion/wiki/Mining-Minigame#deleting-items)
- [changing sounds](https://github.com/volromhacking/pokeemerald-expansion/wiki/Mining-Minigame#changing-sounds)

# DOCS
## How to open it in game
The mini game is accessible through code and scripts, but preferably through scripts. \
The part that needs to be run is just two lines:

```inc
fadescreen FADE_TO_BLACK
special StartMining
```
It can also be accessed through expansions debug menu under the `Utilities...` tab.

## Flags
All flags are located in `./include/constants/mining_minigame.h` and can be turned on/off by setting it to `TRUE` or `FALSE`.
Currently, there is only one flag (`MINING_FLAG_USE_DEFAULT_MESSAGE_BOX`). It specifies which message box to be used in the mini game speech.

![pokeemerald-0](https://github.com/user-attachments/assets/adc2eb7d-9659-495d-82d3-7100e384b72d)
![pokeemerald-1](https://github.com/user-attachments/assets/33909b8f-c21a-43ed-92e6-588748635244)

## Change sounds
You can change the sound effects used in the mini game, by just changing a these macros, which are also located in `./include/constants/mining_minigame.h`:
```c
/*********** SOUNDS ************/
#define MINING_SE_HIT_HAMMER            SE_M_ROCK_THROW
#define MINING_SE_HIT_PICKAXE           SE_M_DIG
#define MINING_SE_HIT_DUG_UP            SE_ICE_STAIRS
#define MINING_SE_WALL_COLLAPSE         SE_M_EARTHQUAKE
#define MINING_SE_TOOL_SWITCH           SE_ROTATING_GATE
#define MINING_SE_ITEM_SPARKLE          SE_RG_CARD_OPEN
```

## Debug
![pokeemerald-2](https://github.com/user-attachments/assets/8e57196f-76ba-459a-bd6b-5712d14c97dc)

This mini game has a debug mode that can be turned on or off like a flag. It too is located in `./include/constants/mining_minigame.h` under the macro `MINING_DEBUG_ENABLE`.
Enabling it, gives you the ability to modify the following things:
- Amount of items to be generated
- Which items to generate
- Which stones to generate
- Max. sprite priority, meaning the sprites are visible even tho they aren't dug up
- Infinite wall hits, meaning the game never ends and you can hit the wall however often you would like

The following macro definitions are available:
```c
/*********** DEBUG FLAGS ************/
#define MINING_DEBUG_ENABLE                                 FALSE

#if MINING_DEBUG_ENABLE == TRUE
    #define MINING_DEBUG_ALL_SPRITES_VISIBLE                FALSE
    #define MINING_DEBUG_INFINITE_HITS                      FALSE
    #define MINING_DEBUG_ENABLE_ITEM_GENERATION_OPTIONS     FALSE
    #define MINING_DEBUG_ENABLE_STONE_GENERATION_OPTIONS    FALSE

    #if MINING_DEBUG_ENABLE_ITEM_GENERATION_OPTIONS == TRUE
        #define MINING_DEBUG_DESIRED_NUMBER_OF_ITEMS   2
        #define MINING_DEBUG_MININGID_ITEM1            MININGID_THUNDER_STONE
        #define MINING_DEBUG_MININGID_ITEM2            MININGID_THUNDER_STONE
        #define MINING_DEBUG_MININGID_ITEM3            MININGID_THUNDER_STONE
        #define MINING_DEBUG_MININGID_ITEM4            MININGID_THUNDER_STONE
    #endif

    #if MINING_DEBUG_ENABLE_STONE_GENERATION_OPTIONS == TRUE
        #define MINING_DEBUG_MININGID_STONE1           MININGID_STONE_MUSHROOM1
        #define MINING_DEBUG_MININGID_STONE2           MININGID_STONE_MUSHROOM2
    #endif
#endif
```

> [!TIP]
> All item and stone IDs, can be found in `./include/constants/mining_minigame.h`

## Dev notes
Old comments I removed from the source code and archived here if I forgot how something worked.
```c
    // Zone Split
    //
    // The wall is splitted into 4x6 tiles zones. Each zone is reserved for 1 item
    //
    // |item1|item3|
    // |item2|item4|
```

```c
// This function draws the individual frames of the stress level indicator:
//      - `offsetIn8` represents the offset to the left side of the screen. The bigger that value, the greater the stress level
//      - `ofs2` represents the offset to the right side of the screen which is needed, to make the indicator flow smoothly.
//      `offsetIn8`: `1 = 32 px` or `1 = 4x 8x8 tiles` afaik
//      `ofs2`:      `1 = 8 px` or `1 = 8x8 tile`
static void StressLevel_UpdateRelativeToFramePos(u8 offsetIn8, u8 ofs2, u16* ptr);
```
```c
// Draws a tile layer (of the terrain) to the screen.
// This function is used to make a random sequence of terrain tiles.
//
// In the switch statement, for example case 0 and case 1 do the same thing. Thats because the layer is a 3 bit integer (2 * 2 * 2 possible nums) and I want multiple probabilies for
// other tiles as well. Thats why case 0 and case 1 do the same thing, to increase the probabily of drawing layer_tile 0 to the screen.
static void Terrain_DrawLayerTileToScreen(u8 x, u8 y, u8 layer, u16* ptr);
```
```c
// These offset values are important because I dont want the sprites to be placed somewhere regarding the center and not the top left corner
//
// Basically what these offset do is this: (c is the center the sprite uses to navigate the position and @ is the point we want, the top left corner; for a 32x32 sprite)
//
// @--|--|
// |--c--|
// |--|--|
//
// x + 16:
//
//    @--|--|
//    c--|--|
//    |--|--|
//
// and finally, y + 16
//
//    (@c)--|--|
//    | - - |--|
//    | - - |--|
//
#define POS_OFFS_32X32 16
#define POS_OFFS_64X64 32
```


# TUTORIALS
## Adding new items
## Deleting items
## Changing sounds