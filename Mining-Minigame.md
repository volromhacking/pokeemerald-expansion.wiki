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

# TUTORIALS
## Adding new items
This sections explains, how to add new items by showing an example. We are gonna add the "Float Stone" which was introduced in Gen V:

![float_stone](https://github.com/user-attachments/assets/0254ce44-21df-4279-b379-bfae93ff2b12)

The sprite has to be 64px by 64px big and needs to be indexed with a palette with 16 colors where the first color is used as the transparency color.

Save the `float_stone.png` and `float_stone.pal` file in `./graphics/mining_minigame/items/`.

Now open `include/constants/mining_minigame.h`. We have add a sprite tag and a mining minigame ID. Add these lines:
```diff
...
    MININGID_THUNDER_STONE,
    MININGID_MOON_STONE,
    MININGID_SUN_STONE,
    MININGID_ODD_KEY_STONE,
    MININGID_SKULL_FOSSIL,
    MININGID_ARMOR_FOSSIL,
+   MININGID_FLOAT_STONE,
};
```
```diff
...
    MINING_TAG_ITEM_ODD_KEY_STONE,
    MINING_TAG_ITEM_SKULL_FOSSIL,
    MINING_TAG_ITEM_ARMOR_FOSSIL,
+   MINING_TAG_ITEM_FLOAT_STONE,

    MINING_TAG_STONE_1X4,
    MINING_TAG_STONE_4X1,
    MINING_TAG_STONE_2X4,
    MINING_TAG_STONE_4X2,
    MINING_TAG_STONE_2X2,
...
```
Now enable the debug system and also enable the item generation options, so we can easily test, if we correctly added the item, later:
```c
#define MINING_DEBUG_ENABLE                                 TRUE

#if MINING_DEBUG_ENABLE == TRUE
    #define MINING_DEBUG_ALL_SPRITES_VISIBLE                TRUE
    #define MINING_DEBUG_INFINITE_HITS                      FALSE
    #define MINING_DEBUG_ENABLE_ITEM_GENERATION_OPTIONS     TRUE
    #define MINING_DEBUG_ENABLE_STONE_GENERATION_OPTIONS    FALSE

    #if MINING_DEBUG_ENABLE_ITEM_GENERATION_OPTIONS == TRUE
        #define MINING_DEBUG_DESIRED_NUMBER_OF_ITEMS   2
        #define MINING_DEBUG_MININGID_ITEM1            MININGID_FLOAT_STONE
        #define MINING_DEBUG_MININGID_ITEM2            MININGID_FLOAT_STONE
        #define MINING_DEBUG_MININGID_ITEM3            MININGID_THUNDER_STONE
        #define MINING_DEBUG_MININGID_ITEM4            MININGID_THUNDER_STONE
    #endif

    #if MINING_DEBUG_ENABLE_STONE_GENERATION_OPTIONS == TRUE
        #define MINING_DEBUG_MININGID_STONE1           MININGID_STONE_MUSHROOM1
        #define MINING_DEBUG_MININGID_STONE2           MININGID_STONE_MUSHROOM2
    #endif
#endif
```

That's it with `include/constants/mining_minigame.h`. Now open `src/mining_minigame.c`.

First, we have to add the `.png` and `.pal` file to the game:
```diff
...
static const u32 gItemSunStoneGfx[] = INCBIN_U32("graphics/mining_minigame/items/sun_stone.4bpp.smol");
static const u16 gItemSunStonePal[] = INCBIN_U16("graphics/mining_minigame/items/sun_stone.gbapal");

static const u32 gItemOddKeyStoneGfx[] = INCBIN_U32("graphics/mining_minigame/items/odd_key_stone.4bpp.smol");
static const u16 gItemOddKeyStonePal[] = INCBIN_U16("graphics/mining_minigame/items/odd_key_stone.gbapal");

static const u32 gItemSkullFossilGfx[] = INCBIN_U32("graphics/mining_minigame/items/skull_fossil.4bpp.smol");
static const u32 gItemArmorFossilGfx[] = INCBIN_U32("graphics/mining_minigame/items/armor_fossil.4bpp.smol");
static const u16 gItemFossilPal[] = INCBIN_U16("graphics/mining_minigame/items/fossil.gbapal");

+ static const u32 gItemFloatStoneGfx[] = INCBIN_U32("graphics/mining_minigame/items/float_stone.4bpp.smol");
+ static const u16 gItemFloatStonePal[] = INCBIN_U16("graphics/mining_minigame/items/float_stone.gbapal");
```

Then we have to create the sprite sheet struct:
```diff
...
static const struct CompressedSpriteSheet sSpriteSheet_ItemSkullFossil =
{
    gItemSkullFossilGfx,
    64 * 64 / 2,
    MINING_TAG_ITEM_SKULL_FOSSIL,
};

static const struct CompressedSpriteSheet sSpriteSheet_ItemArmorFossil =
{
    gItemArmorFossilGfx,
    64 * 64 / 2,
    MINING_TAG_ITEM_ARMOR_FOSSIL,
};

+ static const struct CompressedSpriteSheet sSpriteSheet_ItemFloatStone =
+ {
+    gItemFloatStoneGfx,
+    64 * 64 / 2,
+    MINING_TAG_ITEM_FLOAT_STONE,
+ };

```

The next step is to add an entry for the new item, inside `MiningItemList[]`:

```diff
...
    [MININGID_SKULL_FOSSIL] =
    {
        .bagItemId = ITEM_SKULL_FOSSIL,
        .tag = MINING_TAG_ITEM_SKULL_FOSSIL,
        .sheet = &sSpriteSheet_ItemSkullFossil,
        .paldata = gItemFossilPal,
    },
    [MININGID_ARMOR_FOSSIL] =
    {
        .bagItemId = ITEM_ARMOR_FOSSIL,
        .tag = MINING_TAG_ITEM_ARMOR_FOSSIL,
        .sheet = &sSpriteSheet_ItemArmorFossil,
        .paldata = gItemFossilPal,
    },
+    [MININGID_FLOAT_STONE] =
+    {
+        .bagItemId = ITEM_FLOAT_STONE,
+        .tag = MINING_TAG_ITEM_FLOAT_STONE,
+        .sheet = &sSpriteSheet_ItemFloatStone,
+        .paldata = gItemFloatStonePal,
+    },
};
```
`.bagItemId` is the item id of the item in the players bag.

The next step is to select a rarity for the item. There are three rarities to select. `Common`, `Uncommon`, `Rare`. I am making this item `Uncommon` by adding the mining id to the respective table:
```diff
static const u32 ItemRarityTable_Common[] =
{
    MININGID_HEART_SCALE,
    MININGID_RED_SHARD,
    MININGID_BLUE_SHARD,
    MININGID_YELLOW_SHARD,
    MININGID_GREEN_SHARD,
};

static const u32 ItemRarityTable_Uncommon[] =
{
    MININGID_IRON_BALL,
    MININGID_HARD_STONE,
    MININGID_REVIVE,
    MININGID_EVER_STONE,
+   MININGID_FLOAT_STONE,
};

static const u32 ItemRarityTable_Rare[] =
{
    MININGID_STAR_PIECE,
    MININGID_DAMP_ROCK,
    MININGID_HEAT_ROCK,
    MININGID_REVIVE_MAX,
    MININGID_OVAL_STONE,
    MININGID_LIGHT_CLAY,
    MININGID_ICY_ROCK,
    MININGID_SMOOTH_ROCK,
    MININGID_LEAF_STONE,
    MININGID_FIRE_STONE,
    MININGID_WATER_STONE,
    MININGID_THUNDER_STONE,
    MININGID_MOON_STONE,
    MININGID_SUN_STONE,
    MININGID_ODD_KEY_STONE,
    MININGID_SKULL_FOSSIL,
    MININGID_ARMOR_FOSSIL,
};
```

The last step is to open `tools/mining_minigame/table.json` and add an entry for your item:
```diff
{
    "items": [
...
        {
            "id": "MININGID_SUN_STONE",
            "path": "./graphics/mining_minigame/items/sun_stone.4bpp"
        },
        {
            "id": "MININGID_ODD_KEY_STONE",
            "path": "./graphics/mining_minigame/items/odd_key_stone.4bpp"
        },
        {
            "id": "MININGID_SKULL_FOSSIL",
            "path": "./graphics/mining_minigame/items/skull_fossil.4bpp"
        },
        {
            "id": "MININGID_ARMOR_FOSSIL",
            "path": "./graphics/mining_minigame/items/armor_fossil.4bpp"
        },
+       {
+           "id": "MININGID_FLOAT_STONE",
+           "path": "./graphics/mining_minigame/items/float_stone.4bpp"
+       }
    ],
```

If you have followed these steps correctly and run the game, it should look something like this:
<img width="240" height="160" alt="pokeemerald-0" src="https://github.com/user-attachments/assets/16e495de-498b-4f84-a129-ddf24012555b" />
![debug1](https://github.com/user-attachments/assets/9a9b9c83-2711-4b0d-9f84-85ea01a324dc)

Disabling the debug system makes the item work normally as it should behave in a normal playthrough. 
You might have realized that we skipped the creation of the sprite template or spritepalette struct, or that we have edited a `.json` file.
That is because I wrote the code in a way that removes a lot of steps that you would normally do manually when adding a new item.
I wrote a python script that analyzes the item and stone sprites during compile time and autogenerates a table for the sprite which is then used in game to determine how many tiles need to be uncovered and when a tile is dug up.

## Adding stones
Adding stones starts similar as adding items. I'll be adding this stone as an example. The sprite has to be stored in `graphics/mining_minigame/stones/`:

<img width="64" height="64" alt="stone_test" src="https://github.com/user-attachments/assets/2b26fec8-2c03-4159-ae16-a34e223c466a" />

The difference is that every stone sprite, has the same palette, which is `graphics/mining_minigame/stones/stones.pal`

Now, open `include/constants/mining_minigames.h` and add the following:
```diff
...
    MINING_TAG_STONE_SNAKE1,
    MINING_TAG_STONE_SNAKE2,
    MINING_TAG_STONE_MUSHROOM1,
    MINING_TAG_STONE_MUSHROOM2,
+   MINING_TAG_STONE_TEST,
};
```

```diff
enum
{
    MININGID_NONE,
    MININGID_STONE_1x4,
    MININGID_STONE_4x1,
    MININGID_STONE_2x4,
    MININGID_STONE_4x2,
    MININGID_STONE_2x2,
    MININGID_STONE_3x3,
    MININGID_STONE_SNAKE1,
    MININGID_STONE_SNAKE2,
    MININGID_STONE_MUSHROOM1,
    MININGID_STONE_MUSHROOM2,
+   MININGID_STONE_TEST,
    MININGID_HEART_SCALE,
    MININGID_HARD_STONE,
    MININGID_REVIVE,
    MININGID_STAR_PIECE,
...

```

Change this macro to the last stone, which because I've added it after `MININGID_STONE_MUSHROOM2`, has to be the one I'm adding:
```diff
- #define MINING_COUNT_ID_STONE           MININGID_STONE_MUSHROOM2
+ #define MINING_COUNT_ID_STONE           MININGID_STONE_TEST
```

For debugging purposes and easy checking if we added the stone correctly, enable the debug flag and set both stones to the one we are adding:
```c
/*********** DEBUG FLAGS ************/
#define MINING_DEBUG_ENABLE                                 TRUE

#if MINING_DEBUG_ENABLE == TRUE
    #define MINING_DEBUG_ALL_SPRITES_VISIBLE                TRUE
    #define MINING_DEBUG_INFINITE_HITS                      FALSE
    #define MINING_DEBUG_ENABLE_ITEM_GENERATION_OPTIONS     TRUE
    #define MINING_DEBUG_ENABLE_STONE_GENERATION_OPTIONS    TRUE

    #if MINING_DEBUG_ENABLE_ITEM_GENERATION_OPTIONS == TRUE
        #define MINING_DEBUG_DESIRED_NUMBER_OF_ITEMS   2
        #define MINING_DEBUG_MININGID_ITEM1            MININGID_FLOAT_STONE
        #define MINING_DEBUG_MININGID_ITEM2            MININGID_FLOAT_STONE
        #define MINING_DEBUG_MININGID_ITEM3            MININGID_THUNDER_STONE
        #define MINING_DEBUG_MININGID_ITEM4            MININGID_THUNDER_STONE
    #endif

    #if MINING_DEBUG_ENABLE_STONE_GENERATION_OPTIONS == TRUE
        #define MINING_DEBUG_MININGID_STONE1           MININGID_STONE_TEST
        #define MINING_DEBUG_MININGID_STONE2           MININGID_STONE_TEST
    #endif
#endif
```
That's it for this file. Now open `src/mining_minigame.c`
Add the new sprite to the code:
```diff
static const u16 gStonePal[] = INCBIN_U16("graphics/mining_minigame/stones/stones.gbapal");
static const u32 gStone1x4Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_1x4.4bpp.smol");
static const u32 gStone4x1Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_4x1.4bpp.smol");
static const u32 gStone2x4Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_2x4.4bpp.smol");
static const u32 gStone4x2Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_4x2.4bpp.smol");
static const u32 gStone2x2Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_2x2.4bpp.smol");
static const u32 gStone3x3Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_3x3.4bpp.smol");
static const u32 gStoneSnake1Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_snake1.4bpp.smol");
static const u32 gStoneSnake2Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_snake2.4bpp.smol");
static const u32 gStoneMushroom1Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_mushroom1.4bpp.smol");
static const u32 gStoneMushroom2Gfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_mushroom2.4bpp.smol");
+ static const u32 gStoneTestGfx[] = INCBIN_U32("graphics/mining_minigame/stones/stone_test.4bpp.smol");
```
Then create a sprite sheet and sprite palette struct:
```diff
static const struct CompressedSpriteSheet sSpriteSheet_StoneMushroom2[] =
{
    {gStoneMushroom2Gfx, 64 * 64 / 2, MINING_TAG_STONE_MUSHROOM2},
    {NULL},
};

static const struct SpritePalette sSpritePal_StoneMushroom2[] =
{
    {gStonePal, MINING_TAG_STONE_MUSHROOM2},
    {NULL},
};

+ static const struct CompressedSpriteSheet sSpriteSheet_StoneTest[] =
+ {
+     {gStoneTestGfx, 64 * 64 / 2, MINING_TAG_STONE_TEST},
+     {NULL},
+ };
+
+ static const struct SpritePalette sSpritePal_StoneTest[] =
+ {
+     {gStonePal, MINING_TAG_STONE_TEST},
+     {NULL},
+ };
```
And create a sprite template:

```diff
static const struct SpriteTemplate gSpriteStoneMushroom2 =
{
    .tileTag = MINING_TAG_STONE_MUSHROOM2,
    .paletteTag = MINING_TAG_STONE_MUSHROOM2,
    .oam = &gOamItem64x64,
    .anims = gDummySpriteAnimTable,
    .images = NULL,
    .affineAnims = gDummySpriteAffineAnimTable,
    .callback = SpriteCallbackDummy,
};

+ static const struct SpriteTemplate gSpriteStoneTest =
+ {
+     .tileTag = MINING_TAG_STONE_TEST,
+     .paletteTag = MINING_TAG_STONE_TEST,
+     .oam = &gOamItem64x64,
+     .anims = gDummySpriteAnimTable,
+     .images = NULL,
+     .affineAnims = gDummySpriteAffineAnimTable,
+     .callback = SpriteCallbackDummy,
+ };
```

Now, go to the function definition of `DrawItemSprite(u8 x, u8 y, u8 itemId, u32 itemNumPalTag, u32 itemStateId)` and add the following case to the switch statement:
```diff
...
        case MININGID_STONE_MUSHROOM2:
            LoadSpritePalette(sSpritePal_StoneMushroom2);
            LoadCompressedSpriteSheet(sSpriteSheet_StoneMushroom2);
            CreateSprite(&gSpriteStoneMushroom2, posX + POS_OFFS_64X64, posY + POS_OFFS_64X64, 3);
            break;
+       case MININGID_STONE_TEST:
+           LoadSpritePalette(sSpritePal_StoneTest);
+           LoadCompressedSpriteSheet(sSpriteSheet_StoneTest);
+           CreateSprite(&gSpriteStoneTest, posX + POS_OFFS_64X64, posY + POS_OFFS_64X64, 3);
+           break;
        default: // If Item and not Stone
            gSpriteTemplate = CreatePaletteAndReturnTemplate(MiningItemList[itemId].tag, itemNumPalTag, itemId);
            LoadCompressedSpriteSheet(MiningItemList[itemId].sheet);
            sMiningUiState->buriedItems[itemStateId].spriteId = CreateSprite(&gSpriteTemplate, posX+POS_OFFS_64X64, posY+POS_OFFS_64X64, 3);
            return;
            break;
    }
...
```

The last step is to open `tools/mining_minigame/table.json` and add the stone entry to the table:
```diff
 "stones": [
        {
            "id": "MININGID_STONE_2x2",
            "path": "./graphics/mining_minigame/stones/stone_2x2.4bpp"
        },
...
        {
            "id": "MININGID_STONE_MUSHROOM2",
            "path": "./graphics/mining_minigame/stones/stone_mushroom2.4bpp"
        },
+       {
+           "id": "MININGID_STONE_TEST",
+           "path": "./graphics/mining_minigame/stones/stone_test.4bpp"
+       }
    ]
```

If you followed each step correctly, you should see this:

<img width="240" height="160" alt="pokeemerald-0" src="https://github.com/user-attachments/assets/629a41ba-5958-477b-b190-204dcf1015f8" />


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

# ARCHIVED DEV COMMENTS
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