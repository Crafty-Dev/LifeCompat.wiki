## Adding new custom Bucket Types
Adding new Bucket Types is rather simple. Just create your Bucket Items and register them by calling `registerBucketGroup` from the `BucketCompatibility` class.
For example, if you want to add new wooden Buckets, look at this code:
```java
        BucketCompatibility.registerBucketGroup(
                ResourceLocation.fromNamespaceAndPath(MODID, "wood"), 
                ItemRegistry.WOODEN_BUCKET, 
                ItemRegistry.WOODEN_WATER_BUCKET, 
                ItemRegistry.WOODEN_POWDER_SNOW_BUCKET
        );

```
## Expanding existing Bucket Types
Let's say you've just created your incredible unique `SpecialFluid` and now you want to add a Bucket for it to the default Minecraft Buckets.
For this case, there is an extra method called `addBucketToGroup` or `addBucketsToGroup` (for multiple Buckets) in the `BucketCompatibility` class.
The only thing you have to know is the name of the existing Group. In our example this would be `minecraft:iron` (for the default Buckets) so we can simply use `ResourceLocation.withDefaultNamespace("iron")` as the id.
```java
        BucketCompatibility.addBucketToGroup(
                ResourceLocation.withDefaultNamespace("iron"),
                ModItems.SPECIAL_FLUID_BUCKET
        );
```
Et voilà! There you have your own Buckets added to the Game.
### Info for custom Fluid storages (Tanks, Mod Blocks that can hold fluids, ...)
If you add a custom Block, that should be able to interact with buckets and does not just expand Minecraft's Fluid Blocks like `LiquidBlock` or `SimpleWaterloggableBlock`, consider implementing the `IFluidProvider` interface to ensure that everything concerning Buckets works perfectly. Otherwise it could be, that only the vanilla buckets work.

**Another last Hint**: When you implement Minecraft's `BucketPickup` interface, you don't need to return custom buckets by yourself. Just return the vanilla ones (or custom buckets that belong to the vanilla group) and you will be fine.