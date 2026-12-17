<img width="780" height="320" alt="Securelib Wiki Banner x10" src="https://github.com/user-attachments/assets/aa85c4a5-26e6-4d2f-b6e3-a3283f454a4c" />

# Welcome to the home page of the SecureLib Wiki for Devs!

**Any bug, missing feature or feedback about the API/Utils? Make an issue to about it, I'll be as quick as possible.**

# **Content:**
* [Installation](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Devs#Installation)
* [Adding Blocks](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Devs#Adding-Blocks)
* [API Utils](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Devs#API-Utils)
* [Tags](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Devs#Tags)
* [Resources](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Devs#Resources)

## Installation
Inside your ```build.gradle```, edit the ```repositories``` category to include ```maven { url 'https://jitpack.io' }```.

It should look like this:
```
repositories {
    maven { url 'https://jitpack.io' }
    //Your other repositories
}
```

Then, still in your ```build.gradle```, edit the ```dependencies``` category to include ```implementation 'com.github.RubiiW:SecureLib-NeoForge-1.21.1:VERSION'```.

It should look like this:
```
dependencies {
    implementation 'com.github.RubiiW:SecureLib-NeoForge-1.21.1:VERSION'
    //Your other dependencies
}
```

Make sure to replace ```VERSION``` with the version of the mod you want to use (for instance, the current latest version is ```2.1.1```).

You can then reload your gradle project to download the dependency.

## Adding Blocks
### Registry
To register you own custom SecureLib blocks (like a keypad in this example), you can call the ```registerKeypad()``` method in your mod's main class, passing the custom block as the argument.
```
import net.rubii.securelib.api.SecureLibBlocksRegistry;

@Mod(YourModClass.MODID)
public class YourModClass {
  public YourModClass(IEventBus modEventBus, ModContainer modContainer) {
        SecureLibBlocksRegistry.registerKeypad(YourModBlocksClass.CUSTOM_KEYPAD);
        //Your other Main Class registrations
  }
}
```

Although it's not mandatory, it is recommended to add your custom block to the according tag.
In this example ```data/securelib/tags/block/keypads.json``` should look like this: 
```
{
  "replace":false,
  "values":[
    "yourmodid:yourcustomblockid"
  ]
}
```

The same process can be done for the other blocks, with their according tags and functions.

### Abstract Classes
There are multiple abstract classes in ```net.rubii.securelib.api.block``` and ```net.rubii.securelib.api.block.entity```.

The first three are ```AbstractCardReaderBlock```, ```AbstractKeypadBlock``` and ```AbstractKeypadReaderBlock```.
And the last three are ```AbstractCardReaderBlockEntity```, ```AbstractKeypadBlockEntity``` and ```AbstractKeypadReaderBlockEntity```. 

Their objective is to provide a template to use for blocks using the default Card reading and/or Keypad systems.
You can't use them as-is though, as you will need to override at least two method: 

Note that ```YourCustomBlockEntityClass``` should be extending ```Abstract[CardReader/Keypad/KeypadReader]BlockEntity```

In your custom block class, override this method
```
@Override
@Nullable
public BlockEntity newBlockEntity(@NotNull BlockPos blockPos, @NotNull BlockState blockState) {
    return new YourCustomBlockEntityClass(blockPos, blockState);
}
```

Then, in your custom block entity class, change the constructor to provide a type
```
public YourCustomBlockEntityClass(BlockPos pos, BlockState blockState) {
    super(YourModBlockEntityTypes.CUSTOM_BLOCK_ENTITY_TYPE.get(), pos, blockState);
}
```

Now, if you run the project and try to use your block, you will observe that it does nothing when activated.
Which we will fix in the very next chapter.

### Events
Events are used in the Abstract Blocks to let devs choose the result of player's actions.
There are three types of events in SecureLib: ```SetupEvents```, ```InteractionEvents``` and ```RemovalEvents```.

In this example we will only focus on the second one, ```InteractionEvents```, as it is the most important one.

As we continue from the previous classes, to make your block do something, you can declare a new subclass extending from the ```Abstract[CardReader/Keypad/KeypadReader]Block.InteractionEvents``` subclass. From there, you can override whichever interaction event you want, such as, but not limited to, simply logging a message when activated.

To do this, we will override the activate method in the subclass (for a card reader in this example):
```
public class InteractionEvents extends AbstractCardReaderBlock.InteractionEvents {
    @Override
    public ItemInteractionResult activate(Level level, Player player, AbstractCardReaderBlockEntity be, BlockPos pos) {
        if (!level.isClientSide()) {
            YourModClass.LOGGER.info("Activated!");
        }

        return ItemInteractionResult.SUCCESS;
    }
}
```

Note: you can also call the super() method should you want to hook into the event instead of replacing it.

After adding your event, you will need to replace the superclass' ```interactionEvents``` variable.
You can do this simply in your block's constructor:
```
public YourCustomBlockClass(Properties properties, SoundEvent enableSound, SoundEvent disableSound, SoundEvent failSound, boolean informative) {
    super(properties, enableSound, disableSound, failSound, informative);
    this.interactionEvents = new InteractionEvents(); //Make sure this InteractionEvents class is your block's subclass
}
```

This can also be applied for the two other event classes and their respecting events.

## API Utils
```net.rubii.securelib.api.SecureLibUtils``` is a class that contains methods to ease the use of SecureLib's frequency and clearance(s) system.

* ```boolean hasNoFrequency()``` returns true if the provided frequency is not set. Can accept a Block Entity, an ItemStack or an Int.
* ```boolean hasNoClearance()``` returns true if the provided clearance(s) is/are not set. Can accept a Block Entity, an ItemStack or Int(s).
* ```boolean hasNoData()``` returns true if both provided clearance(s) and frequency are not set. Can accept a Block Entity, an ItemStack or Ints.
* ```boolean matchFrequency()``` returns true if both provided frequencies matches. Can accept Block Entities, ItemStacks or Ints.
* ```boolean hasRequiredClearance()``` returns true if the item clearance is superior or equal to the block one. Can accept Block Entities, ItemStacks or Ints.
* ```boolean hasRequiredClearances()``` returns true if the item clearances are superior or equal to the block one. Can accept Block Entities, ItemStacks or Ints.
* ```CardInteractionResult canInteract()``` returns a CardInteractionResult based on the provided frequencies and clearances. Can accept Block Entities, ItemStacks or Ints.
* ```CardInteractionResult canTriInteract()``` returns a CardInteractionResult based on the provided frequencies and tri-clearances. Can accept Block Entities, ItemStacks or Ints.
* ```int getFrequency()``` returns the provided holder's frequency. Can accept Block Entities or ItemStacks.
* ```ItemStack setFrequency()``` returns the provided holder with it's new frequency applied. Can accept ItemStacks only (Block Entities Compat Untested).
* ```int getClearance()``` returns the provided holder's clearance. Can accept Block Entities or ItemStacks.
* ```ItemStack setClearance()``` returns the provided holder with it's new clearance applied. Can accept ItemStacks, BlockEntities and Ints.
* ```int getLClearance()``` returns the provided holder's left (L) clearance. Can accept Block Entities or ItemStacks.
* ```int getMClearance()``` returns the provided holder's middle (M) clearance. Can accept Block Entities or ItemStacks.
* ```int getRClearance()``` returns the provided holder's right (R) clearance. Can accept Block Entities or ItemStacks.
* ```ItemStack setClearances()``` returns the provided holder with it's new clearances applied.Can accept ItemStacks, BlockEntities and Ints.
* ```ItemStack keycard()``` returns the (optional) input keycard with the input name, color abd with an option for tooltip visualisation. Can accept ItemStacks (optional), Components, RGB values (String/Int.s) and Booleans.
* ```boolean isSkeleton()``` returns true if the item can interact with any frequency/clearance (part of the Skeleton Keycards tag). Can accept ItemStacks only.
* ```boolean isTriData()``` returns true if the block uses the tri-data system, if no data is set in the block, it will be considered false. Can accept BlockEntities only.

The CardInteractionResult enum has the following values:
* ```SUCCESS``` -> Returned when the frequencies match and the item clearance is superior or equal to the block one.
* ```FREQUENCY_FAIL``` -> Returned when the frequencies doesn't match but the item clearance is superior or equal to the block one.
* ```CLEARANCE_FAIL``` -> Returned when the fequencies match but the item clearance is inferior to the block one.
* ```COMPLETE_FAIL``` -> Returned when the frequencies doesn't match and the item clearance is inferior to the block one.
* ```BLOCK_NO_DATA``` -> Returned when the block has no data but the item has.
* ```ITEM_NO_DATA``` -> Returned when the block has data but the item doesn't.
* ```BOTH_NO_DATA``` -> Returned when neither the block or item has data.

## Tags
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

## Resources
* Icon 
<img width="240" height="240" alt="SecureLib Icon x10" src="https://github.com/user-attachments/assets/6724fc2a-d274-46fd-9474-436c60a4ee48" />

* Banner
<img width="780" height="240" alt="SecureLib Banner x10" src="https://github.com/user-attachments/assets/cb48e57f-c63f-4fb0-846e-43200ce2770a" />

* Devs Banner
<img width="780" height="320" alt="SecureLib Devs Banner x10" src="https://github.com/user-attachments/assets/8c767152-0e0a-49c3-b347-09f7b54dc569" />

* Players Banner
<img width="780" height="320" alt="SecureLib Players Banner x10" src="https://github.com/user-attachments/assets/96f1aa5d-f5a1-4eeb-a2d8-6954e58c6c08" />

* Requires SecureLib Button
<img width="780" height="320" alt="Requires SecureLib Widget x10" src="https://github.com/user-attachments/assets/32cdea4d-2065-43a7-be24-dfadfc564e38" />


```
<a href="https://modrinth.com/mod/securelib/">
  <img src="https://github.com/user-attachments/assets/32cdea4d-2065-43a7-be24-dfadfc564e38" alt="Requires SecureLib" width="156" height="64">
</a>
```