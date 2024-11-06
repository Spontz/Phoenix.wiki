Welcome to the Phoenix demoengine wiki!

# Ok but... what is a demoengine?
It is the engine that is being used by [Spontz](https://spontz.org) to create all our [demos](https://en.wikipedia.org/wiki/Demoscene).
The engine is constantly evolving, so do not expect that an old demo will be able to be executed with the latest demoengine version. Normally every demo has their specific demoengine version. That's why when we release a demo, we release it all together (demoengine and assets, and even in some cases, the demoeditor too)

# What... what... demoeditor?
Of course! we deliver as well the infamous [Dungeon demoeditor](https://github.com/Spontz/Dungeon), that works with the demoengine as a perfect tandem!
The demoeditor allows you to create sections, add assets like textures, sounds, etc... and edit your precious shaders!
By using "sections" you will be able to play sound, draw an image, a 3D model, or apply special efx to your demo.
![](https://github.com/Spontz/Phoenix/blob/master/img/demoeditor.png)

# Editor and Engine philosophy
The editor/engine from Spontz is highly inspired in programs like After effects, which is based on a timeline, and a set of layers that are executed sequentially from top to down.
This layers are named `sections` in our world, and basically you can add this bar sections to create an effect.
For example, if you want to play a sound from second 0 to 10, you must create a section type `sound` and specify in the parameters the sound that you want to play. That sound should be placed first in the `pool folder` first! (the right panel of the demoeditor).