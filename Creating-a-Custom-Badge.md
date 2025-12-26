So, you want to create your own badges. Well, it should be pretty easy! There is a dedicated folder in the mod that allows you to place all of your custom badges in, which is aptly named `/custom/`. 

Each file should just be a bunch of `SMODS.Seal` in a row. You will also need to provide an image file for both the badge atlas and the badge applier atlas, and you may need to put the localization into the `SMODS.Seal` object itself, since this project does not currently support additional localization files. All images should be 71x95 px per card image.

# To Start: Create a file in `custom/` and add the `SMODS.Atlas` Definitions
Create a `.lua` file in the `custom/` directory with any name you want. Then, add the two SMODS.Atlas definitions for the Badges and the Appliers respectively.
I don't actually know if the order matters, but it is preferable to load the atlas before the Badges so that the Badges know what atlas image to use. You may have to drop the atlas images in the assets folder for proper loading.

Example from the mod itself:
```
SMODS.Atlas { -- All Badges
	-- Key for code to find it with
	key = "PMBadges",
	-- The name of the file, for the code to pull the atlas from
	path = "PMBadges.png",
	-- Width of each sprite in 1x size
	px = 71,
	-- Height of each sprite in 1x size
	py = 95
}

SMODS.Atlas { -- All Appliers
	-- Key for code to find it with
	key = "PMAppliers",
	-- The name of the file, for the code to pull the atlas from
	path = "PMAppliers.png",
	-- Width of each sprite in 1x size
	px = 71,
	-- Height of each sprite in 1x size
	py = 95
}
```

# Then define each badge as a `SMODS.Seal` in the same file
There are a few differences between how a Seal is normally defined and how a Badge is defined, or rather, extra variables: 

* `badge`: This must be set to `true` always so that the game/mod knows that this seal is a badge.
* `cns_atlas`: This is the atlas for the badge appliers.
* `cns_pos`: This is the position on the badge applier atlas that the card is on. If left empty, it defaults to the `pos` of the badge itself.
* `cost`: Seals don't normally have a cost, but if this variable is set, the associated badge applier will automatically have this cost variable. Instead, it will default to costing $3.
* `unique`: Set this to true if you want this badge to only be applied to one Joker at a time. If set to true and a Joker has this badge, the associated badge applier will not appear in the shop until the Joker gains a different badge or gets sold.

You don't have to worry about the Badge potentially showing up on normal Cards, as they can only be applied via the Badge Appliers.
The way you implement the badge is outside the scope of this tutorial, but a badge can have the same contexts as any Joker. It essentially acts as a second ability for a Joker.

# Done!
You should be done! Thanks to some coding magic, any time you define a new Badge, the mod will automatically make an appropriate consumable card for the badge applier. You can check the mod to see if your custom badges loaded. They should be at the very end of the list.
