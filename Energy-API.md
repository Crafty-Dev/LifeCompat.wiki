Implementing energy logic for your blocks is quite simple but requires a few steps. To make this tutorial more understandable, let's say you want to create an `EnergyGenerator`, an `EnergyStorage` and an `EnergyConsumer`.

**Info**: This guide assumes basic knowledge of minecraft modding. It won't explain how to add a block or a blockEntity.

## Creating Energy Providers
To create your fantastic `EnergyGenerator`, you first need to create its `BlockEntity`. So start creating a class called `EnergyGeneratorBlockEntity` and let it extend from the `AbstractEnergyProvider` class.
```java
public class BriquetteGeneratorBlockEntity extends AbstractEnergyProvider {

    public EnergyGeneratorBlockEntity(BlockEntityType<?> blockEntityType, BlockPos blockPos, BlockState blockState, int energyCacheSize) {
        super(blockEntityType, blockPos, blockState, energyCacheSize);
    }

}
```
You will notice that there is a parameter called `energyCacheSize` in the constructor. This parameter defines the amount of energy your block can store as a "buffer". Although your block isn't an energy container it needs at least a small energy cache so it can manage energy transfer and overflow. Since a number of zero wouldn't work and too small numbers don't make any sense, let's set the cache size to **5000** energy units.

In addition to the new constructor parameter, there are a bunch of new methods you need to override. You can see a detailed explanation [here](https://github.com/Crafty-Dev/LifeCompat/wiki/Energy-API#adding-new-custom-bucket-types).

To implement them in your code look at this snippet:
```java
public class EnergyGeneratorBlockEntity extends AbstractEnergyProvider {

    public EnergyGeneratorBlockEntity(BlockEntityType<?> blockEntityType, BlockPos blockPos, BlockState blockState) {
        super(blockEntityType, blockPos, blockState, 5000);
    }

    @Override
    public boolean isTransferring(ServerLevel level, BlockPos pos, BlockState state) {
        return true;
    }

    @Override
    public boolean isGenerating(ServerLevel level, BlockPos pos, BlockState state) {
        return true;
    }

    @Override
    public List<Direction> getOutputDirections(ServerLevel level, BlockPos pos, BlockState state) {
        return List.of(Direction.UP);
    }

    @Override
    public int getMaxOutput(ServerLevel level, BlockPos pos, BlockState state) {
        return 40;
    }

    @Override
    public int getGenerationPerTick(ServerLevel level, BlockPos pos, BlockState state) {
        return 20;
    }
}
```
For our example generator we say that it is constantly generating 20 energy units per tick with a maximum output of 40 energy units.
We also set the output side to `List.of(Direction.UP)`, so it can only output its energy to blocks above.
As a last step in our `BlockEntity` class we need to create its `tick` method. In this method we need to call the `energyTick` method found in the `AbstractEnergyProvider` class.
```java
    public static void tick(Level level, BlockPos blockPos, BlockState blockState, BriquetteGeneratorBlockEntity blockEntity) {
        if(level.isClientSide())
            return;

        blockEntity.energyTick((ServerLevel) level, blockPos, blockState);
    }
```
The `energyTick` method needs a ServerLevel so make sure you call it only from the server side. The method automatically informs the client about the new changes so don't worry about that.

Now that we've finished our `BlockEntity` we have to create the generator block itself. To make your life a bit easier, there is a class called `BaseEnergyBlock` which provides a lot of helper code. It contains I/O-properties for each side and logic for looping through them when the player is shift-right-clicking with an empty hand. This class also takes care of the drops (stored energy is automatically added) and contains a method called `BaseEnergyBlock.getIOMode` which returns the `IOMode` for the given side considering the blocks facing.

**Info**: When you create an energy block with a facing property, consider using the `BaseEnergyBlock.FACING` & `BaseEnergyBlock.HORIZONTAL_FACING` properties.

Here's the code for our block:
```java
public class EnergyGeneratorBlock extends BaseEnergyBlock {

    //The Codec Minecraft needs
    public static final MapCodec<EnergyGeneratorBlock > CODEC = simpleCodec(EnergyGeneratorBlock ::new);

    protected EnergyGeneratorBlock (Properties properties) {
        super(properties);
    }

    @Override
    protected MapCodec<? extends BaseEntityBlock> codec() {
        return CODEC;
    }

    @Nullable
    @Override
    public BlockEntity newBlockEntity(BlockPos blockPos, BlockState blockState) {
        return new EnergyGeneratorBlockEntity(blockPos, blockState);
    }
}
```
Now you need to add the I/O-properties for your block:
```java
    @Override
    protected void createBlockStateDefinition(StateDefinition.Builder<Block, BlockState> builder) {
        builder.add(IO_TOP);
    }
```
Here we define for which sides of our block, we need I/O functionality.
Possible values are:
- IO_FRONT
- IO_BACK
- IO_LEFT
- IO_RIGHT
- IO_TOP
- IO_BOTTOM

Technically we are ready to go now but it is recommended to override the `validIOModes` method:
```java
    @Override
    public List<IOMode> validIOModes() {
        return List.of(IOMode.OUTPUT, IOMode.NONE);
    }
```
By overriding this method you tell the `BaseEnergyBlock` through which Modes the block should iterate when the player changes the mode.
For example, an energy provider does not need an `IOMode.INPUT` or an `IOMode.IO` most of the time, because a generator usually does not need extra power.

And there you go! You've successfully created a block that provides energy compatibility.
Ok... you still need to register your block and its blockEntity when you haven't done that yet, but I think you're capable of doing that.

## Creating Energy Consumers


## Creating Energy Containers

## Classes
### AbstractEnergyProvider
- `boolean isTransferring(ServerLevel level, BlockPos pos, BlockState state);`
   - Default: `false`
   - Returns whether the block should be able to transfer its energy to other blocks. You can implement block-dependant (e.g. depending on the `BlockState`) logic here, but for a simple generator it should simply be set to `true`. Otherwise the generator won't transfer it's energy to attached 
cables or Blocks.

- `boolean isGenerating(ServerLevel level, BlockPos pos, BlockState state);`
   - Default: `false`
   - Returns whether the block is currently generating energy.

- `List<Direction> getOutputDirections(ServerLevel level, BlockPos pos, BlockState state);`
   - Default: `List.of()`
   - Returns a list of directions to which the block can output its energy.

- `int getMaxOutput(ServerLevel level, BlockPos pos, BlockState state);`
   - Default: `0`
   - Returns the maximum amount of energy that can be transferred to other blocks (per tick)

- `int getGenerationPerTick(ServerLevel level, BlockPos pos, BlockState state);`
   - Default: `0`
   - Returns the amount of energy currently produced by the block. Does not have to match with the maximum output

### AbstractEnergyConsumer
