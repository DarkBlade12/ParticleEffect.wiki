# Usage
## Usage for all effects:
* `ParticleEffect.NAME.display(float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, double range);`
* `ParticleEffect.NAME.display(float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, List<Player> players);`
* `ParticleEffect.NAME.display(float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, Player... players);`

## Usage for directional effects:
* `ParticleEffect.NAME.display(Vector direction, float speed, Location center, double range);`
* `ParticleEffect.NAME.display(Vector direction, float speed, Location center, List<Player> players);`
* `ParticleEffect.NAME.display(Vector direction, float speed, Location center, Player... players);`

## Usage for colorable effects:
* `ParticleEffect.NAME.display(OrdinaryColor color, Location center, double range);`
* `ParticleEffect.NAME.display(OrdinaryColor color, Location center, List<Player> players);`
* `ParticleEffect.NAME.display(OrdinaryColor color, Location center, Player... players);`
* `ParticleEffect.NAME.display(NoteColor color, Location center, double range);`
* `ParticleEffect.NAME.display(NoteColor color, Location center, List<Player> players);`
* `ParticleEffect.NAME.display(NoteColor color, Location center, Player... players);`

## Usage for effects which require data:
* `ParticleEffect.NAME.display(ItemData data, float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, double range);`
* `ParticleEffect.NAME.display(ItemData data, float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, List<Player> players);`
* `ParticleEffect.NAME.display(ItemData data, float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, Player... players);`
* `ParticleEffect.NAME.display(ItemData data, Vector direction, float speed, Location center, double range);
* `ParticleEffect.NAME.display(ItemData data, Vector direction, float speed, Location center, List<Player> players);
* `ParticleEffect.NAME.display(ItemData data, Vector direction, float speed, Location center, Player... players);`
* `ParticleEffect.NAME.display(BlockData data, float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, double range);`
* `ParticleEffect.NAME.display(BlockData data, float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, List<Player> players);`
* `ParticleEffect.NAME.display(BlockData data, float offsetX, float offsetY, float offsetZ, float speed, int amount, Location center, Player... players);`
* `ParticleEffect.NAME.display(BlockData data, Vector direction, float speed, Location center, double range);`
* `ParticleEffect.NAME.display(BlockData data, Vector direction, float speed, Location center, List<Player> players);`
* `ParticleEffect.NAME.display(BlockData data, Vector direction, float speed, Location center, Player... players);`

# Classes needed:
* ParticleEffect class (Imports of ReflectionUtils are not included, you have to import that by yourself if you don't have this class in the same package as your ParticleEffect class!)
* ReflectionUtils class (now compact and documentated)