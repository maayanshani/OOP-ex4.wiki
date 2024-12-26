## Layer Structure

allread exist: Maybe it's enough? 
They added a link for the layer subject https://moodle.huji.ac.il/2024-25/course/format/tiles/mod_view.php?cmid=60134
```
public final class Layer {
    public static final int
        BACKGROUND      = -200,
        STATIC_OBJECTS  = -100,
        DEFAULT         =  0,
        FOREGROUND      =  100,
        UI              =  200;
```

| Layer Number | Layer Name         | Description                        |
|--------------|--------------------|------------------------------------|
| -200 (Layer.BACKGROUND)            | SKY_LAYER (Background)  | The sky as the base layer.         |
| -100 (Layer.STATIC_OBJECTS)           | SUN_HALO_LAYER          | The glowing halo around the sun.   |
| -99 (Layer.STATIC_OBJECTS+1)           | SUN_LAYER               | The sun itself.                    |
| -98 (Layer.STATIC_OBJECTS+2)            | CLOUDS_LAYER (Clouds & Rain)     | Includes clouds and rain effects.  |
| -97 (Layer.STATIC_OBJECTS+3)           | TREES_TRUNKS_LAYER       | Trunks of the trees.               |
| -96 (Layer.STATIC_OBJECTS+4)           | TREE_LEAVES_LAYER       | Leaves on the trees.               |
| 0 (Layer.DEFAULT)           | AVATAR_LAYER (Avatar, Fruits, Ground) | The main character, fruits, and the ground. |
| 1 (Layer.DEFAULT+1)           | NIGHT_LAYER             | The night layer for transitions.   |
| 200 (Layer.UI)           | ENERGY_LAYER             | The layer where the energy is shown   |


## Task Details

### 1. Sky
- **Action**: Simple object addition

### 2. Ground
- **Classes**:
  - **Block**: Create a new class `Block` (How?)
  - **Terrain**: Create a new class `Terrain` (How?)

### 3. Light and Darkness
- **Classes**:
  - **Night**: Create a new class `Night` and add a new `Block` object.
- **Features**:
  - Use `Transition` for changing transparency with a callback (code is given).

### 4. Sun
- **Classes**:
  - **Sun**: Create a new class `Sun` and initialize a `GameObject`.
- **Features**:
  - Use `Transition` for sun animations.

### 5. Sun Halo
- **Classes**:
  - **SunHalo**: Create a new class `SunHalo` and initialize a `GameObject`.
- **Features**:
  - Update location dynamically.

### 6. Avatar
- **Classes**:
  - **Avatar**: Create a new `Avatar` class.
- **Features**:
  - Constructor is provided.
  - Add methods: `gainEnergy`, `wasteEnergy`, and `addEnergy`.
  - Implement animations and jumping.

### 7. Flora
- **Classes**:
  - **Flora**: Create a class `Flora` with methods for creating trees.
- **Features**:
  - Create static trees.
  - Add moving leaves with transitions and delays.
  - Add fruits with collision strategies.

### 8. Cloud
- **Classes**:
  - Create a new `Block` for clouds.
- **Features**:
  - Implement cloud movements and rain effects.

### 9. Infinity World
- **Classes**:
  - **Camera**: Implement a new class `Camera`.
- **Features**:
  - Create new objects dynamically while running using random seeds.

## DESIGN QUESTIONS:
- (M&R On Monday) our layers (background sky, ground, sun and sunHalo, night, trees trunk, trees leaves, avatar, fruits, clouds)
- (Maayan) the advantages of Block class instead of just GameObject - onCollision method
- (Rotem) the "create" methods for Night, Sun, SunHalo (create method instead of adding Sun itself)
- (Rotem) how to update the sunHalo location (override update or use addComponent with lambda)?
- (Maayan) showing the energy - how to update it? contain a class or use callback?
- (M&R On Monday) changing in the avatar - how to update other object obout a jump?

