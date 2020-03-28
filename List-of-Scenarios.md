### **List of Scenarios**

Here are a full list of scenarios that UhcCore offers. In some updates, new scenarios are added, and feel free to add suggestions for more scenarios in our [discord server](https://discord.gg/fDCaKMX)!

1. CUTCLEAN : No furnaces required. Ores and animal drops are automatically smelted. Apple rates are 5%, flint rates are 90%, and No lapis is needed for enchanting.
2. FIRELESS: Players cannot take fire damage. 
3. BOWLESS: Players are not able to craft bows.
4. RODLESS: Fishing rods are not craftable.
5. SHIELDLESS: Shields are not craftable.
6. BLOODDIAMONDS: When mining a diamond ore, the player will take half a heart of damage.
7. TIMBER: Breaking a log of a tree will cause the whole tree to fall down.
8. HORSELESS: Players are not able to tame horses/donkeys.
9. TIMEBOMB: After killing a player, their loot will drop into a double chest. The chest will explode 30 seconds later.
1.     NOFALL("No-Fall", UniversalMaterial.FEATHER, NoFallListener.class, "&6Nofall&7:", "&7- Fall damage is off."),
1.     BESTPVE("BestPvE", UniversalMaterial.REDSTONE, BestPvEListener.class, "&6Best PvE&7:", "&7- Each player will be added to the \"Best PvE List\" at the start of the game.", "&7- While being on the list , you will gain 1 extra heart every 10 minutes.", "&7- Once a player takes damage, the player will be removed from the list.", "&7- If you kill a player, you are added back to the list."),
1.     TRIPLEORES("Triple Ores", UniversalMaterial.REDSTONE_ORE, TripleOresListener.class, "&6Triple Ores&7:", "&7- Ores drop in threes."),
1.     DOUBLEORES("Double Ores", UniversalMaterial.REDSTONE_ORE, DoubleOresListener.class, "&6Double Ores&7:", "&7- Ores drop in pairs."),
1.     TEAMINVENTORY("Team Inventory", UniversalMaterial.CHEST, null, "&6Team Inventory&7:", "&7- Each team has an extra inventory that all members from the team can view by using /teaminventory."),
1.     NOCLEAN("No-Clean", UniversalMaterial.QUARTZ, NoCleanListener.class, "&6NoClean&7:", "&7- Gives you 30 seconds of invincibility after a kill.", "&7- Attacking other players will remove this PvP Protection."),
1.     HASTEYBOYS("Hastey Boys", UniversalMaterial.DIAMOND_PICKAXE, HasteyBoysListener.class, "&6HasteyBoys&7:", "&7- Every tool you craft will have Efficiency 3 and Unbreaking 1"),
1.     LUCKYLEAVES("Lucky Leaves", UniversalMaterial.OAK_LEAVES, LuckyLeavesListener.class, "&6LuckyLeaves&7:", "&7- Trees have a 0.5% chance of dropping a Golden Apple."),
1.     BLEEDINGSWEETS("Bleeding Sweets", UniversalMaterial.BOOK, BleedingSweetsListener.class, "&6BleedingSweets&7", "&7- On death a player drops 1 diamond, 5 gold, 1 book, 2 string and 16 arrows"),
1.     DOUBLEGOLD("Double Gold", UniversalMaterial.GOLD_INGOT, DoubleGoldListener.class, "&6DoubleGold&7:", "&7- The original amount of gold will double when mined."),
1.     GOLDLESS("Gold Less", UniversalMaterial.GOLD_ORE, GoldLessListener.class, "&6GoldLess&7:", "&7- When gold is mined, it will disappear and is not obtainable."),
1.     FLOWERPOWER("FlowerPower", UniversalMaterial.SUNFLOWER, FlowerPowerListener.class, "&6FlowerPower&7:", "&7- Break flowers to receive items."),
1.     SWITCHEROO("Switcheroo", UniversalMaterial.ARROW, SwitcherooListener.class, "&6Switcheroo&7:", "&7- When you shoot someone, you trade places with them"),
1.     VEINMINER("Vein Miner", UniversalMaterial.COAL_ORE, VeinMinerListener.class, "&6VeinMiner&7:", "&7- Mining a block while crouched breaks blocks of the same type in a chain reaction", "&7- Only works when using the correct tool for the block type"),
1.     DRAGONRUSH("DragonRush", UniversalMaterial.DRAGON_EGG, DragonRushListener.class, "&6DragonRush&7:", "&7- In dragon rush the goal is to kill the dragon.", "&7- The first team to kill the dragon wins!", "&7- There is a end portal at 0 0"),
1.     LOVEATFIRSTSIGHT("Love At First Sight", UniversalMaterial.POPPY, LoveAtFirstSightListener.class, "&6Love At First Sight&7:", "&7- In this scenario you are not able to choose your teammates trough the team selection inventory.", "&7- Teams are created by clicking on someone in game."),
1.     FASTLEAVESDECAY("Fast Leaves Decay", UniversalMaterial.ACACIA_LEAVES, FastLeavesDecayListener.class, "&6Fast Leaves Decay&7:", "&7- In this scenario after breaking all logs of a tree the leaves will be gone within seconds"),
1.     SKYHIGH("Sky High", UniversalMaterial.FEATHER, SkyHighListener.class, "&6Sky High&7:", "&7- In this scenario after 30 minutes you will start taking damage every 30 seconds while not above y=120"),
1.     FASTSMELTING("Fast Smelting", UniversalMaterial.FURNACE, FastSmeltingListener.class, "&6Fast Smelting&7:", "&7- In this scenario item smelting is sped up 5 times."),
1.     SUPERHEROES("Super Heroes", UniversalMaterial.NETHER_STAR, SuperHeroesListener.class, "&6Super Heroes&7:", "&7- Each player will gain a special ability.", "&7- The powers are speed 1, strength 1, resistance 2, invisibility, 6 extra hearts, and jump boost 4."),
1.     ANONYMOUS("Anonymous", UniversalMaterial.NAME_TAG, AnonymousListener.class, "&6Anonymous&7:", "&7- All player names are distorted."),
1.     GONEFISHING("Gone Fishing", UniversalMaterial.FISHING_ROD, GoneFishingListener.class, "&6Gone Fishing&7:", "&7- At the beginning of the game everyone gets a lure 3 luck of the sea 3 rod."),
1.     INFINITEENCHANTS("Infinite Enchants", UniversalMaterial.ENCHANTING_TABLE, InfiniteEnchantsListener.class, "&6Infinite Enchants&7:", "&7- At the beginning of the game everyone gets 64 enchantment tables, anvils, lapis blocks and a lot of XP."),
1.     CHILDRENLEFTUNATTENDED("Children Left Unattended", UniversalMaterial.WOLF_SPAWN_EGG, ChildrenLeftUnattended.class, "&6Children Left Unattended&7:", "&7- When a teammate dies you receive a speed potion and a tamed wolf."),
1.     SILENTNIGHT("Silent Night", UniversalMaterial.CLOCK, SilentNightListener.class, "&6Silent Night&7:", "&7- At night death messages, name tags, and chat are disabled."),
1.     // TODO: Fix bugs before releasing. SHAREDHEALTH("Shared Health", UniversalMaterial.RED_DYE, SharedHealthListener.class, "&6Shared Health&7:", "&7- All damage taken is shared between all team members."),
1.     PERMAKILL("PermaKill", UniversalMaterial.IRON_SWORD, PermaKillListener.class, "&6PermaKill&7:", "&7- When a player dies, it toggles perma day/night."),
1.     WEAKESTLINK("Weakest Link", UniversalMaterial.DIAMOND_SWORD, WeakestLinkListener.class, "&6Weakest Link&7:", "&7- Every 10 minutes the person with the least health will perish.", "&7- If everyone is at the same health no one will die."),
1.     EGGS("Eggs", UniversalMaterial.EGG, EggsScenarioListener.class, "&6Eggs&7:", "&7- When you throw an egg, a random mob will spawn where it lands.", "&7- This includes enderdragons and withers.", "&7- When you kill a chicken, there is a 5% chance of it dropping an egg."),
1.     NOGOINGBACK("No Going Back", UniversalMaterial.NETHER_BRICK, null, "&6No Going Back&7:", "&7- Once you go through a nether portal in the overworld, you can't go back to the overworld."),
1.     DOUBLEDATES("Double Dates", UniversalMaterial.RED_BANNER, DoubleDatesListener.class, "&6Double Dates&7:", "&7- Players join with a chosen team and are combined randomly with another team."),
1.     FLYHIGH("Fly High", UniversalMaterial.ELYTRA, FlyHighListener.class, 9, "&6Fly High&7:", "&7- Players spawn with a elytra."),
1.     PORTALRUSH("Portal Rush", UniversalMaterial.END_PORTAL_FRAME, PortalRushListener.class, "&6Portal Rush!&7:", "&7- There is an end portal and nether portal in all dimensions at 0,0."),
1.     STONELESS("Stoneless", UniversalMaterial.STONE, StonelessListener.class, "&6Stoneless!&7:", "&7- There is no stone on the map, all of it is air."  ),
1.     WATERLESS("Waterless", UniversalMaterial.WATER_BUCKET, WaterlessListener.class, "&6Waterless!&7:", "&7- There is no water on the map, all of it is lava."  ),
1.     THOR("Thor", UniversalMaterial.ANVIL, ThorListener.class, "&Thor!&7:", "&7- Lightning will strike a random block within the border zone every tick." ),
1.     LAVARISES("Lava Rises", UniversalMaterial.MAGMA_BLOCK, LavaRisesListener.class, "&Lava Rises!&7:", "&7-Lava will rise every 15 seconds, replacing all air blocks at that y level." ),
1.     RANDOMIZEDITEMS("Randomized Items", UniversalMaterial.EXPERIENCE_BOTTLE, RandomizedItemsListener.class, "&6Randomized Items&7:", "&7- Every block broken will drop random items." ),
1.     RANDOMPOTIONS("Random Potions", UniversalMaterial.SPLASH_POTION, RandomPotionListener.class, "&Random Potion effects!&7:", "&7-Right clicking on a non-edible item will give u a random potion effect." ),
1.     TNTRAIN("TNT Rain", UniversalMaterial.TNT, TntRainListener.class, "&TNT rain!&7:", "&7-TNT will fall on a random block in the zone every tick!" ),
1.     UPSIDEDOWNCRAFTING("Upside Down Crafting", UniversalMaterial.CRAFTING_TABLE, UpsideDownCraftsListener.class, 13,"&6Upside Down Crafting&7:", "&7- This scenario flips all crafts upside down.");