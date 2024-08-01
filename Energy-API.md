Implementing energy logic for your blocks is quite simple but requires a few steps. To make this tutorial more understandable, let's say you want to create an `EnergyGenerator`, an `EnergyConsumer` and an `EnergyContainer`.

**Info**: This guide assumes basic knowledge of minecraft modding. It won't explain how to add a block or a blockEntity.

## Creating Energy Providers
To create your fantastic `EnergyGenerator`, you first need to create its `BlockEntity`. So start creating a class called `EnergyGeneratorBlockEntity` and let it extend from the `AbstractEnergyProvider` class.
```java
public class EnergyGeneratorBlockEntity extends AbstractEnergyProvider {

    public EnergyGeneratorBlockEntity(BlockEntityType<?> blockEntityType, BlockPos blockPos, BlockState blockState, int energyCacheSize) {
        super(blockEntityType, blockPos, blockState, energyCacheSize);
    }

}
```
You will notice that there is a parameter called `energyCacheSize` in the constructor. This parameter defines the amount of energy your block can store as a "buffer". Although your block isn't an energy container it needs at least a small energy cache so it can manage energy transfer and overflow. Since a number of zero wouldn't work and too small numbers don't make any sense, let's set the cache size to **5000** energy units.

In addition to the new constructor parameter, there are a bunch of new methods you need to override. You can see a detailed explanation [here](https://github.com/Crafty-Dev/LifeCompat/wiki/Energy-API#abstractenergyprovider).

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
    public static void tick(Level level, BlockPos blockPos, BlockState blockState, EnergyGeneratorBlockEntity blockEntity) {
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
    public static final MapCodec<EnergyGeneratorBlock> CODEC = simpleCodec(EnergyGeneratorBlock::new);

    protected EnergyGeneratorBlock(Properties properties) {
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

    @Nullable
    @Override
    public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level level, BlockState blockState, BlockEntityType<T> blockEntityType) {
        return createTickerHelper(blockEntityType, ModBlockEntities.YOUR_BLOCK_ENTITY, EnergyGeneratorBlockEntity::tick);
    }
}
```
Don't forget the `getTicker` method here!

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
**Info**: Make sure to read the [previous paragraph](https://github.com/Crafty-Dev/LifeCompat/wiki/Energy-API#creating-energy-providers) too, because there are some basic things explained, that I won't explain here again. If you already did that, you're good to go.

Creating our fantastic `EnergyConsumer` does not differ as much from the creation of our `EnergyProvider`. Simply create a class called `EnergyConsumerBlockEntity` and make it extend from the `AbstractEnergyConsumer` class.
```java
public class EnergyConsumerBlockEntity extends AbstractEnergyConsumer {


    public EnergyConsumerBlockEntity(BlockEntityType<?> blockEntityType, BlockPos blockPos, BlockState blockState, int energyCacheSize) {
        super(blockEntityType, blockPos, blockState, energyCacheSize);
    }
}
```
Again, we have our `energyCacheSize` parameter in the constructor that defines the amount of energy this consumer can store. In our example we set it to **5000** energy units.

There are also a bunch of methods that you need to override. A detailed list can be found [here](https://github.com/Crafty-Dev/LifeCompat/wiki/Energy-API#abstractenergyconsumer).

Let's have a quick look at this code:
```java
public class EnergyConsumerBlockEntity extends AbstractEnergyConsumer {


    public EnergyConsumerBlockEntity(BlockEntityType<?> blockEntityType, BlockPos blockPos, BlockState blockState, int energyCacheSize) {
        super(blockEntityType, blockPos, blockState, energyCacheSize);
    }

    @Override
    public boolean isAccepting(ServerLevel world, BlockPos pos, BlockState state) {
        return true;
    }

    @Override
    public boolean isConsuming(ServerLevel level, BlockPos pos, BlockState state) {
        return true;
    }

    @Override
    public List<Direction> getInputDirections(ServerLevel world, BlockPos pos, BlockState state) {
        return List.of(Direction.DOWN);
    }

    @Override
    public int getMaxInput(ServerLevel world, BlockPos pos, BlockState state) {
        return 40;
    }

    @Override
    public int getConsumptionPerTick(ServerLevel world, BlockPos pos, BlockState state) {
        return 20;
    }

    @Override
    protected void performAction(ServerLevel level, BlockPos pos, BlockState state) {

    }
}
```
Now we've defined our `EnergyConsumer` so that it is constantly taking 20 energy units per tick with a maximum input of 40 energy units. We also set the input side to `List.of(Direction.DOWN)`, so the the block can only receive energy from below.

You might have noticed one big difference to the `AbstractEnergyProvider`. The `performAction` method. In this method you can implement your blocks functionality. It is called each tick (as long as there's enough energy) and consumes as much energy as currently returned by the `getConsumptionPerTick` method. You don't have to manage the energy stuff yourself.

As a last step for our consumer blockEntity we need to create a `tick` method and call the `energyTick` method from there. Again, it has to be a server side call and all client update logic is managed by the parent class.
```java
    public static void tick(Level level, BlockPos pos, BlockState state, EnergyConsumerBlockEntity blockEntity){
        if(level.isClientSide())
            return;

        blockEntity.energyTick((ServerLevel) level, pos, state);
    }
```
After creating the consumer blockEntity, we now need to create the block class.
We take the same approach as when adding the `EnergyGeneratorBlock` by creating a class called `EnergyConsumerBlock` and let it extend from the `BaseEnergyBlock`.
```java
public class EnergyConsumerBlock extends BaseEnergyBlock {

    //The Codec Minecraft needs
    public static final MapCodec<EnergyConsumerBlock> CODEC = simpleCodec(EnergyConsumerBlock::new);

    protected EnergyConsumerBlock(Properties properties) {
        super(properties);
    }

    @Override
    protected MapCodec<? extends BaseEntityBlock> codec() {
        return CODEC;
    }

    @Nullable
    @Override
    public BlockEntity newBlockEntity(BlockPos blockPos, BlockState blockState) {
        return new EnergyConsumerBlockEntity(blockPos, blockState);
    }

    @Nullable
    @Override
    public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level level, BlockState blockState, BlockEntityType<T> blockEntityType) {
        return createTickerHelper(blockEntityType, ModBlockEntities.YOUR_BLOCK_ENTITY, EnergyConsumerBlockEntity::tick);
    }
}
```
Don't forget the `getTicker` method here!

Now you need to add the I/O-properties for your block:
```java
    @Override
    protected void createBlockStateDefinition(StateDefinition.Builder<Block, BlockState> builder) {
        builder.add(IO_BOTTOM);
    }
```
We can then override `validIOModes` to make our block only contain `IOMode.INPUT` and `IOMode.NONE`
```java
    @Override
    public List<IOMode> validIOModes() {
        return List.of(IOMode.INPUT, IOMode.NONE);
    }
```
There you go! You've successfully created a block that consumes energy. Ok... again... if you're capable of registering the block and its blockEntity to the game. :D

## Creating Energy Containers
When you think about it, an energy container is nothing else than a combination of an energy provider and consumer. So adding one should be quite easy for you if you read the previous paragraphs. Create your `EnergyContainerBlockEntity`, let it extend from  the `AbstractEnergyContainer` class and override the methods you can find [here](https://github.com/Crafty-Dev/LifeCompat/wiki/Energy-API#abstractenergyprovider) and [here](https://github.com/Crafty-Dev/LifeCompat/wiki/Energy-API#abstractenergyconsumer). Since energy containers are a bit tricky to deal with when it comes to managing I/O stuff, when you don't pay attention, it could happen that your container outputs some energy it just received from a neighbor container and then the neighbor container outputs this energy instantly back to your container. In this case you would have created an **infinite loop**. To prevent this type of issue, LifeCompat offers a class called `SimpleEnergyStorageBlockEntity` that manages all the problematic stuff for you.
```java
public class EnergyContainerBlockEntity extends SimpleEnergyStorageBlockEntity {

    public EnergyContainerBlockEntity (BlockEntityType<?> blockEntityType, BlockPos blockPos, BlockState blockState, int energyCapacity) {
        super(blockEntityType, blockPos, blockState, energyCapacity);
    }

    @Override
    public int getMaxInput(ServerLevel world, BlockPos pos, BlockState state) {
        return 0;
    }

    @Override
    public int getMaxOutput(ServerLevel level, BlockPos pos, BlockState state) {
        return 0;
    }
}
```
It also overrides all the basic methods, so you only have to override `getMaxInput` and `getMaxOutput`.

**Info**: When you're extending from `SimpleEnergyStorageBlockEntity`, you don't need to create a `tick` method if you don't need extra functionality besides the energy logic. In your block class you can then simply return `SimpleEnergyStorageBlockEntity::tick` as the tick method.

**Info**: When you're creating a very complex energy container for some reason you may want to override some other methods or just implement the logic yourself by extending the `AbstractEnergyContainer` class.

Now you can create the actual block:
```java
public class EnergyContainerBlock extends BaseEnergyBlock {

    //The Codec Minecraft needs
    public static final MapCodec<EnergyContainerBlock > CODEC = simpleCodec(EnergyContainerBlock::new);

    protected EnergyContainerBlock(Properties properties) {
        super(properties);
    }

    @Override
    protected MapCodec<? extends BaseEntityBlock> codec() {
        return CODEC;
    }

    @Nullable
    @Override
    public BlockEntity newBlockEntity(BlockPos blockPos, BlockState blockState) {
        return new EnergyContainerBlockEntity(blockPos, blockState);
    }

    @Nullable
    @Override
    public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level level, BlockState blockState, BlockEntityType<T> blockEntityType) {
        return createTickerHelper(blockEntityType, ModBlockEntities.YOUR_BLOCK_ENTITY, SimpleEnergyContainerBlockEntity::tick);
    }
}
```
And as a last step, you have to tell the block which sides are going to be the I/O compatible sides. You can also override `validIOModes` here, but I think for an energy container it would make sense to leave it at the default values.
```java
    @Override
    protected void createBlockStateDefinition(StateDefinition.Builder<Block, BlockState> builder) {
        builder.add(IO_FRONT, IO_BACK, IO_LEFT, IO_RIGHT, IO_TOP, IO_BOTTOM);
    }
```
And there you have your Energy container!
## Creating Energy Cables
Energy cables are a bit different to the previous 3 blocks. Because they are usually able to connect to each side in the same way and therefore don't need a facing property, their class looks a bit different. Although you might think we would extend from the `AbstractEnergyContainer` here, we don't do so here. Well, technically we do, but we use a modified version called `SimpleEnergyCableBlockEntity`. This class manages all the "cable related stuff" and let's us create a full compatible cable-blockEntity in just a few lines of code.

For this example, let's say we wan't to create a `BasicEnergyCable` for our mod.
```java
public class BasicEnergyCableBlockEntity extends SimpleEnergyCableBlockEntity {

    public BasicEnergyCableBlockEntity(BlockPos blockPos, BlockState blockState) {
        super(ModBlockEntities.BASIC_ENERGY_CABLE_BLOCK, blockPos, blockState, 2000);
    }

    @Override
    public int getMaxInput(ServerLevel serverLevel, BlockPos blockPos, BlockState blockState) {
        return 40;
    }

    @Override
    public int getMaxOutput(ServerLevel serverLevel, BlockPos blockPos, BlockState blockState) {
        return 40;
    }
}
```
With this code we say that our cable will have a buffer of 2000 energy units and maximum I/O values of 40 energy units per tick.

**Info**: It is not recommended to use different values for `getInput` and `getOutput`, because most of the time that doesn't make sense.

Like with the `EnergyContainer` we just created, we don't need a `tick` method here, when we don't want to add custom logic. Simply use the `SimpleEnergyCableBlockEntity::tick` method in your cables block class.

Speaking of blocks..., here is our `BasicEnergyCableBlock`:
```java
public class BasicEnergyCableBlock extends BaseEnergyCable {

    public static final MapCodec<BasicEnergyCableBlock> CODEC = simpleCodec(BasicEnergyCableBlock::new);

    public BasicEnergyCableBlock(Properties properties) {
        super(properties);
    }

    @Override
    protected MapCodec<? extends BaseEntityBlock> codec() {
        return CODEC;
    }


    @Nullable
    @Override
    public BlockEntity newBlockEntity(BlockPos blockPos, BlockState blockState) {
        return new BasicEnergyCableBlockEntity(blockPos, blockState);
    }

    @Nullable
    @Override
    public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level level, BlockState blockState, BlockEntityType<T> blockEntityType) {
        return createTickerHelper(blockEntityType, ModBlockEntities.BASIC_ENERGY_CABLE_BLOCK, SimpleEnergyCableBlockEntity::tick);
    }
}
```
This time we do not extend from the `BaseEnergyBlock` class, but from the `BaseEnergyCable` class. This class already defines I/O-properties for each side and adds them to the block.

**Info**: These are not the same properties we used for our normal energy blocks.

Here's a list of all properties the `BaseEnergyCable` contains:
- NORTH
- EAST
- SOUTH
- WEST
- UP
- DOWN
- ENERGY

The `ENERGY` property defines whether the block does currently contain energy (or is connected to a cable that does). Each of the other values contains a `ConnectionState` which is mainly used to determine the correct model. Your code for the block shape could look like this:
```java
    @Override
    protected VoxelShape getShape(BlockState blockState, BlockGetter blockGetter, BlockPos blockPos, CollisionContext collisionContext) {
        VoxelShape shape = DEFAULT_SHAPE;

        if (blockState.getValue(NORTH) != ConnectionState.NONE)
            shape = Shapes.or(shape, SHAPE_NORTH);

        if (blockState.getValue(EAST) != ConnectionState.NONE)
            shape = Shapes.or(shape, SHAPE_EAST);

        if (blockState.getValue(SOUTH) != ConnectionState.NONE)
            shape = Shapes.or(shape, SHAPE_SOUTH);

        if (blockState.getValue(WEST) != ConnectionState.NONE)
            shape = Shapes.or(shape, SHAPE_WEST);

        if (blockState.getValue(UP) != ConnectionState.NONE)
            shape = Shapes.or(shape, SHAPE_UP);

        if (blockState.getValue(DOWN) != ConnectionState.NONE)
            shape = Shapes.or(shape, SHAPE_DOWN);

        return shape;
    }
```
Of course you have to create your own shapes and models, because the library can't know which model you want to use.

But there it is. Your first own energy cable! I hope this guide helped you while developing with the LifeCompat Library. If you still have questions or recommendations, feel free to open a new issue [here](https://github.com/Crafty-Dev/LifeCompat/issues).

## Important Classes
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
   - Returns the amount of energy currently produced by the block. Does not have to match with the maximum output.

### AbstractEnergyConsumer
- `boolean isAccepting(ServerLevel world, BlockPos pos, BlockState state);`
   - Default: `false`
   - Returns whether the block should be able to accept energy from other blocks. You can implement block-dependant (e.g. depending on the `BlockState`) logic here, but for a simple consumer it should simply be set to `true`. Otherwise the consumer won't receive energy from attached cables or blocks

- `boolean isConsuming(ServerLevel level, BlockPos pos, BlockState state);`
   - Default: `false`
   - Returns whether the block is currently cunsuming energy for actions.

- `List<Direction> getInputDirections(ServerLevel world, BlockPos pos, BlockState state);`
   - Default: `List.of()`
   - Returns a list of directions from which the block can receive energy.

- `public int getMaxInput(ServerLevel world, BlockPos pos, BlockState state);`
   - Default: `0`
   - Returns the maximum amount of energy that can be received from other blocks (per tick)

- `public int getConsumptionPerTick(ServerLevel world, BlockPos pos, BlockState state);`
   - Default: `0`
   - Returns the amount of energy currently consumed by the block. Does not have to match with the maximum input.
