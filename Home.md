Welcome to the mhff wiki!
<html><body>
<!--StartFragment--><h2>Structure of "userN" Files</h2>
<h3><a id="user-content-character-section" class="anchor" aria-hidden="true" href="https://github.com/svanheulen/mhff/wiki/MH4U-user1-Format#character-section"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Character Section</h3>


Offset (Hex) | Size | Description
-- | -- | --
00000 | 24 | Name
00018 | 1 | Gender
00019 | 1 | Face
0001a | 1 | Hair style
0001b | 1 | Clothing type
0001c | 1 | Voice
0001d | 1 | Eye color
0001e | 1 | Features type
0001f | 3 | Features color (24bit RGB)
00022 | 3 | Hair color (24bit RGB)
00025 | 3 | Clothing color (24bit RGB)
00028 | 3 | Skin tone (24bit RGB)
0002B | 1 | Unknown (padding)
0002C | 4 | Hunter rank
00030 | 4 | Total HR points
00034 | 4 | Funds
00038 | 4 | Play time (MH4G)
0003C | 4 | Play time (MH4)
00040 | 28 | Equipped weapon
0005C | 28 | Equipped chest armor
00078 | 28 | Equipped arms armor
00094 | 28 | Equipped waist armor
000B0 | 28 | Equipped legs armor
000CC | 28 | Equipped head armor
000E8 | 28 | Equipped talisman
00104 | 2 | Equipment box index for equipped weapon
00106 | 2 | Equipment box index for equipped chest armor
00108 | 2 | Equipment box index for equipped arms armor
0010A | 2 | Equipment box index for equipped waist armor
0010C | 2 | Equipment box index for equipped legs armor
0010E | 2 | Equipment box index for equipped head armor
00110 | 2 | Equipment box index for equipped talisman
00112 | 78 | Unknown
0015E | 2 | Item box slot 1, item ID
00160 | 2 | Item box slot 1, item count
... | ... | ...
0173A | 2 | Item box slot 1400, item ID
0173C | 2 | Item box slot 1400, item count
0173E | 28 | Equipment box slot 1
... | ... | ...
0BB32 | 28 | Equipment box slot 1500
0BB4E | 2 | Palico equipment box slot 1, equipment type
0BB50 | 2 | Palico equipment box slot 1, equipment ID
... | ... | ...
0C4AA | 2 | Palico equipment box slot 600, equipment type
0C4AC | 2 | Palico equipment box slot 600, equipment ID
0C4AE | 2 | Unknown (padding)
0C4B0 | 232 | Main Palico
0C598 | 1372 | Unknown
0CAF4 | 2 | Gunner pouch slot 1, item ID
0CAF6 | 2 | Gunner pouch slot 1, item count
... | ... | ...
0CB10 | 2 | Gunner pouch slot 8, item ID
0CB12 | 2 | Gunner pouch slot 8, item count
0CB14 | 2 | Item pouch slot 1, item ID
0CB16 | 2 | Item pouch slot 1, item count
... | ... | ...
0CB70 | 2 | Item pouch slot 24, item ID
0CB72 | 2 | Item pouch slot 24, item count
0CB74 | 4404 | Unknown
0DCA8 | 304 | Registered guild quest 1
... | ... | ...
0E758 | 304 | Registered guild quest 10
0E888 | 24 | Unknown
0E8A0 | 4 | Caravan points
0E8A4 | 12 | Unknown
0E8B0 | 264 | Expedition (low)
0E9B8 | 264 | Expedition (high)
0EAC0 | 264 | Expedition (g-rank)
0EBC8 | 1396 | Unknown (guild hall hunters?)
0F13C | 2 | Palico leadership forte count
0F13E | 2 | Palico gighting forte count
0F140 | 2 | Palico protection forte count
0F142 | 2 | Palico support forte count
0F144 | 2 | Palico healing forte count
0F146 | 2 | Palico bombing forte count
0F148 | 2 | Palico stealing forte count
0F14A | 2 | Palico treasure forte count
0F14C | 2 | Palico launching forte count
0F14E | 2 | Palico stamina forte count
0F150 | 488 | Unknown
0F338 | 232 | First stringer Palico 1
... | ... | ...
0F6D8 | 232 | First stringer Palico 5
0F7C0 | 232 | Reserve Palico 1
... | ... | ...
12428 | 232 | Reserve Palico 50
12510 | 240 | Unknown

<!--EndFragment-->
</body>
</html>Structure of "userN" Files
