## Example [example](https://github.com/AdaptorMC/CauldronApi/blob/1.21/src/main/java/net/adaptor/cauldron/common/init/ModCauldronRecipe.java) Look into example use

## Implement
1. create a new class then implement CauldronRecipeProvider 
2. create your custom recipes
3. in your `ModInitializer` CauldronRecipeRegistry.registerRecipeProvider(new YourModRecipe()); //replace to your class that create