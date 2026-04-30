<img width="780" height="320" alt="Securelib Wiki Banner x10" src="https://github.com/user-attachments/assets/aa85c4a5-26e6-4d2f-b6e3-a3283f454a4c" />

# Welcome to the home page of the SecureLib Wiki for Devs!

**Content:**
* [Installation](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Devs#Installation)
* [Block Registry](https://github.com/RubiiW/SecureLib-NeoForge-1.21.1/wiki/Devs#Block-Registry)
* [API Utils]()

## Installation
Inside your ```build.gradle```, edit the ```repositories``` category to include ```maven { url 'https://jitpack.io' }```. It should look like this:

```
repositories {
    maven { url 'https://jitpack.io' }
}
```

Then, still in your ```build.gradle```, edit the ```dependencies``` category to include ```implementation 'com.github.RubiiW:SecureLib-NeoForge-1.21.1:VERSION'```.

It should look like this. Make sure to replace ```VERSION``` with the version of the mod you want to use (for instance, the currently latest ```1.6.0```).
```
dependencies {
    implementation 'com.github.RubiiW:SecureLib-NeoForge-1.21.1:VERSION'
}
```
You can then reload your gradle project to download the dependencies.

## Block Registry
To register you own custom SecureLib blocks (like a keypad in this example), you can call the ```registerKeypad()``` method in your mod's main class, passing the custom block as the argument.
```
import net.rubii.securelib.api.SecureLibBlocksRegistry;

@Mod(YourModClass.MODID)
public class YourModClass {
  public YourModClass(IEventBus modEventBus, ModContainer modContainer) {
        SecureLibBlocksRegistry.registerKeypad(YourModBlocksClass.CUSTOM_KEYPAD);
        //Add your remaining code below
  }
}
```

Although it's not mendatory, it is recommanded to add your custom block to the according tag.
In this example ```data/securelib/tags/block/keypads.json``` should look like this: 
```
{
  "replace":false,
  "values":[
    "yourmodid:yourcustomblockid"
  ]
}
```