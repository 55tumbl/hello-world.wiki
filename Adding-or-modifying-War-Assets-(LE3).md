- [55tumbl](https://www.nexusmods.com/users/57559146), August 2023

[Introduction](#introduction)  
[Definition of the War Assets](#definition)      
[Conclusion](#conclusion)  

<a name="introduction"/>

## Introduction


<a name="definition"/>

## Definition of the War Assets

We will start by going over the definition of all the data associated with the War Assets in vanilla. It can be found in the ``BioUI.xml`` file (that you obtain by decompiling ``Coalesced.bin`` by drag&dropping it onto Mod Manager). More precisely, we are interested in the section named ``sfxgame.sfxgawassetshandler``:

![](https://raw.githubusercontent.com/55tumbl/hello-world/master/images/ME/GAW_01.png)

The property name "allassets" contains an array, in which each item corresponds to one "Galaxy At War Asset" object with all its properties. You can also see the detail of this in ``SFXGame.pcc`` (``Default__SFXGAWAssetsHandler``) as in the figure below. Though you should note that these values are overriden by those in the Coalesced file (``BioUI.xml``), and thus don't necessarily always have the actual values.

![](https://raw.githubusercontent.com/55tumbl/hello-world/master/images/ME/GAW_02.png)

Let's briefly go over all the properties of the GAW Assets:

* **ID**: This is simply the ID of the asset, which must be unique.
* **AssetName**: The internal name of the asset.
* **Type**: It can take the following values, only the first two (Military and Modifier) display in the War Terminal on the Normandy and contribute to the Military Strength of the War Assets.
    * GAWAssetType_Military. This is the basic War Asset.
    * GAWAssetType_Modifier. This is a modifier to a basic War Asset. It shows as "Update" in the War Terminal.
    * GAWAssetType_Intel, GAWAssetType_Salvage. These correspond to various things that you can retrieve from scanning in the galaxy map (Intel to get stats boosts in Liara's cabin, or credits to Salvage).
    * GAWAssetType_Artifact and GAWAssetType_Artifact. These correspond to quest related items that you can retrieve from scanning in the galaxy map.
    * GAWAssetType_Device, GAWAssetType_Treasure. These are apparently unused.






