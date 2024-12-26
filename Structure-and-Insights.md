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
| 1            | Sky (Background)  | The sky as the base layer.         |
| 2            | Sun Halo          | The glowing halo around the sun.   |
| 3            | Sun               | The sun itself.                    |
| 4            | Clouds & Rain     | Includes clouds and rain effects.  |
| 5            | Tree Trunks       | Trunks of the trees.               |
| 6            | Tree Leaves       | Leaves on the trees.               |
| 7            | Avatar, Fruits, Ground | The main character, fruits, and the ground. |
| 8            | Night             | The night layer for transitions.   |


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

