<img width="780" height="320" alt="Securelib Players Banner x10" src="https://github.com/user-attachments/assets/b50b4ea8-9a48-460d-9c18-ff4537adcea5" />

# Welcome to the home page of the SecureLib Wiki for Players!

### Any special needs about the mod/features?
Make an issue to suggest it, I'll be as quick as possible to review and add it (if it fits).

### For Modpack makers:
You can use this mod in your modpack if you give proper credit.

## **Content:**
* [Recipes](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Players#Recipes)
* [Clearance & Frequency System](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Players#Clearance--Frequency-System)
* [Tri-Data System](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Players#The-New-Tri-Data-System)
* [Tags](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Players#Tags)

### Recipes:
#### INGREDIENTS:
**Data Chip**

![Data Chip Recipe](https://cdn.modrinth.com/data/cached_images/6b2ef351e412ac786adacebff3f13bed18ba6351.png)

**Magnetic Band**

![Magnetic Band Recipe](https://cdn.modrinth.com/data/cached_images/3d8e244d53935012b5992f7c22316ddde26d0595.png)

**Blank Card**

![Blank Card Recipe](https://cdn.modrinth.com/data/cached_images/a76397ee46bbad2e1c36fe7dc645ac3323d97f06.png)

#### ITEMS:
**Keycard**

![Keycard Recipe](https://cdn.modrinth.com/data/cached_images/411582e4b356ef1f4ef88d8bdc1dab01a06ed4ce.png)

**Tricard**

![Tricard Recipe](https://cdn.modrinth.com/data/cached_images/490ea6571a68a2460fada34c322e58ce52a916ea.png)

**Reader Editor**

![Reader Editor Recipe](https://cdn.modrinth.com/data/cached_images/71d526165d280479b5310ce0675a97f0a2f0e8c7.png)

**Tri-Reader Editor**

![Tri-Reader Editor Recipe](https://cdn.modrinth.com/data/cached_images/e69c3b4f70ab497ab3d1b4c9aadc231cd6f919df.png)

#### BLOCKS:
**Card Writer**

![Card Writer Recipe](https://cdn.modrinth.com/data/cached_images/90d66e5d4610e88ca7309e1a3c6e07b5876f8176.png)

**Tricard Writer**

![Tricard Writer Recipe](https://cdn.modrinth.com/data/cached_images/cd2502f4186784563645f39117e7fe0f08774979.png)

**Card Printer**

![Card Printer Recipe](https://cdn.modrinth.com/data/cached_images/cf5c32f25bc86b816f4d24ac6ec686fca05be346.png)

**Card Reader**

![Card Reader Recipe](https://cdn.modrinth.com/data/cached_images/cea83b2df82c8b429d1a69ed5ba83a8bc3f638e6.png)

### Clearance & Frequency System
**You can finally make your own security infrastructure for your ~~Nuclear Power Plant~~ spider farm!**

- The Clearance is a value between 1 and 9, any Keycard can open Card Readers with an equal or greater Clearance, for instance, a Keycard with a clearance of 4 can interact with a Card Reader wich Clearance is 1, 2, 3 or 4.
- The Frequency is a text that defines which elements can interact in your infrastructure, for instance, a Keycard with a Frequency of "TestFreq1" won't be able to interact with a Card Reader of Frequency "TestFreq2".
- ⚠️Frequencies are **hashed**, that means that anyone can see them, but no one can reproduce them easily. For instance, "TestFreq1" will output "800698151" and "TestFreq2" will output "800698152", which means that you can decrypt your way to a frequency, hardly.⚠️

### The New Tri-Data System
- The Tri-Data System uses 3 different clearances, a left one (L), middle one (M), and right one (R). All of them are numbers between 0 to 3 (inclusive)
- In order to interact with objects using a Tri-Data System, the 3 clearances must be equal or higher than the block's one.
- It's like having 3 keycards with 3 readers that would need to be active at the same time. Except it's combined in 1 item and 1 block.

### Tags
This is the list of SecureLib's block tags:
* ```securelib:card_readers```
* ```securelib:keypad_readers```
* ```securelib:keypads```

This is the list of SecureLib's item tags:
* ```securelib:skeleton_keycards```
* ```securelib:cards``` (used for all types of cards)
* ```securelib:keycards```
* ```securelib:data_recievers``` (used for writing frequencies and clearances on items)
* ```securelib:keypad_bypass``` (used to detect items that should not open the keypad menu)
* ```securelib:tricards```
* ```securelib:tridata_receivers``` (used for writing frequencies and 3 clearances on items)
