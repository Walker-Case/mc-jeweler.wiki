Adding an effect is for the most part, relatively simple!

First, create a class that implements the interface [IJewelryEffect](https://github.com/Walker-Case/mc-jeweler/blob/main/src/main/java/com/walkercase/jeweler/effect/IJewelryEffect.java).

To obtain the current effect level use [EffectAPI#getEffectValue](https://github.com/Walker-Case/mc-jeweler/blob/cbe9ae47196af4eb275a7d2a77cde2436626615b/src/main/java/com/walkercase/jeweler/api/EffectAPI.java#L296).

Next you will need to create a singleton instance of that class and register it via [EffectAPI#register](https://github.com/Walker-Case/mc-jeweler/blob/cbe9ae47196af4eb275a7d2a77cde2436626615b/src/main/java/com/walkercase/jeweler/api/EffectAPI.java#L233C24-L233C32).

Update your lang files in your assets and add some way to obtain this effect such as a gem cut effect!