- [55tumbl](https://www.nexusmods.com/users/57559146), August 2023

[Introduction](#introduction)  
[Definition of the War Assets](#definition)   
[How War Assets are acquired and saved](#acquire)       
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
* **AssetName**: The internal name of the asset, which must also be unique.
* **Type**: It can take the following values, only the first two (Military and Modifier) display in the War Terminal on the Normandy and contribute to the Military Strength of the War Assets.
    * GAWAssetType_Military. This is the basic War Asset.
    * GAWAssetType_Modifier. This is a modifier to a basic War Asset. It shows as "Update" in the War Terminal.
    * GAWAssetType_Intel, GAWAssetType_Salvage. These correspond to various things that you can retrieve from scanning in the galaxy map (Intel to get stats boosts in Liara's cabin, or credits to Salvage).
    * GAWAssetType_Artifact and GAWAssetType_Quest. These correspond to quest related items that you can retrieve from scanning in the galaxy map.
    * GAWAssetType_Device, GAWAssetType_Treasure. These are apparently unused.
* **SubType**: This is only defined for assets of type Military, and can take the following values: GAWAssetSubType_Ground, GAWAssetSubType_Fleet, GAWAssetSubType_None. I'm not sure this is actually used by the game in any way.
* **StartingStrength**: For a Military asset, this is its Military Strength. For Salvage and Artifact assets, it corresponds to the amount of credits received for finding the asset. For other asset types (Modifier, Intel, Quest), it is set to 0.
* **GUIName** and **GUIDescription**: these are the TLK id numbers of the strings for the name and description of the asset.
* **bIsExploration** is set to TRUE when the asset is retrieved from scanning in the galaxy map.
* **ModTargets[]** This is only for assets of type Modifier, it is an array where each entry is like ``(TargetID=6,Value=50)``, in this case meaning that this asset updates the Military asset with ID=6, and changes its Military Strenght by +50. One Modifier asset can update several Military assets.
* **UnlockPlotStates[]** is an array of the Plot Bools that are set to TRUE as a consequence of acquiring the asset. This is typically (exclusively?) used for the assets of type Artifact/Quest, since retrieving the asset is a task necessary to make progress in a quest.
* **GUICategoryID** This is the ID of the asset category (e.g. Asari, Crucible). It is defined only for Military assets.
* **DebugConditionalDescription** I guess this was used for debugging during development. Not sure if it can be used to debug during mod development.
* **bShowNotificationOnAward** This is self-explanatory: if set to TRUE, the game will show a notification when the asset is acquired.
* **ImagePath** This is the image associated with the asset.
* **NotificationImagePath** This is the image associated with the notification.

Just below all this in ``BioUI.xml``, you will also see the property ``gawguicategories``, which contains an array of all the War Asset categories (e.g. Asari, Crucible). Modifying the categories, and how the different assets are split into those categories is a possibility (and Expanded Galaxy Mod does it), but obviously it's not going to be very compatibility-friendly.

<a name="acquire"/>

## How War Assets are acquired and saved

You may have noticed that there is nothing in the definition of the assets relating to how they are acquired (except for ``bIsExploration``, which I'm not even sure is actually used by the game). This aspect is taken care of, in different ways, by the various parts of the game that may give the player these Assets. In case of Assets obtained by scanning planets in the Galazy Map, the Assets are added as "features" to the objects containing the planetary information (in ``BioD_Nor_203aGalaxyMap.pcc``).

![](https://raw.githubusercontent.com/55tumbl/hello-world/master/images/ME/GAW_03.png)

For other assets, the most common way to deliver them to the player is via sequence objects. As you can see in the figure below, there are several ``SFXSeqAct_`` dedicated to the management of War Assets (some are defined in ``SFXGame.pcc``, others in the map files).

![](https://raw.githubusercontent.com/55tumbl/hello-world/master/images/ME/GAW_04.png)

Once acquired, the Assets are recorded in the save file, with just two numbers per asset: ``ID`` and ``Value``. These numbers correspond respectively to the unique ``ID`` of the Asset (as defined in ``BioUI.xml``), and the current Military Strength associated with Military-type Assets. For Modifier Assets, the ``Value`` is 0. For other Assets (Salvage, Artifact), the value would be the ``StartingValue``, but this is no longer used once the credits are received. You can see (and modify) the Assets acquired with the Trilogy Save Editor, under the ``Raw Data`` tab: expand the ``Player`` section and then the ``War Assets`` section.

Let's take the example of the Alliance Third Fleet, currrently displaying in the War Terminal with a Military Strength of 115:
![](https://raw.githubusercontent.com/55tumbl/hello-world/master/images/ME/GAW_05.png)

As we can see below, the Alliance Third Fleet (Military Asset with ``ID=4``) has a starting strength of 90, is recorded in the save file with ``Value=115``. This is because the Alliance Cruiser London was acquired as well (Modifier Asset with ``ID=37`` and ``ModTargets[0]=(TargetID=4,Value=25)``, and updated the value of the Military Strength of the Third Fleet. The Modifier Asset is recorded in the save file as well (to ensure that it is not acquired twice), but with ``Value=0``.

![](https://raw.githubusercontent.com/55tumbl/hello-world/master/images/ME/GAW_05.png)


A consequence of this is that the Military Strength of the Assets defined in ``BioUI.xml`` is only taken into account at the moment the Asset is acquired. If you make a mod that changes the ``StartingValue`` or the ``ModTargets`` fields of an existing asset, these changes will only affect the game if the mod was installed at the moment the Asset is acquired. Installing the mod afterwards will not change the Asset values retrospectively. One way around this is to install my mod [War Assets Tweaks](https://www.nexusmods.com/masseffectlegendaryedition/mods/1733), which forces the game to recalculate the value of the Assets. Shameless plug maybe, but that part of the mod was made exactly for this.



