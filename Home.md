# OOP-ex4

## Instructions
Don't use magic numbers and magic strings. all the time use them through the constants file.

## Tasks and Responsibilities
More details after the chart


| Number | Description           | Responsible | Progress | Notes       |
|--------|-----------------------|-------------|----------|-------------|
| 0      | Initial Build         | Maayan      |   DONE   |             |
|        | Constants Class       | Maayan      |          |             |
|        | Build Layers          | Rotem       |          |             |
| 1      | Sky and Additions     | Rotem       |          |             |
| 2.1    | Ground                | Maayan      |          |             |
| 2.2    | Terrain               | Maayan      |          |Possible to add cartoon for fruits|
| 3      | Light and Darkness    | Rotem       |          |             |
| 4 + 5  | Sun & SunHalo         | Rotem       |          |             |
| 6      | Avatar                | Maayan      |          |A lot.<br>Need to divide to parts.<br>Possible to add cartoon for the avatar|
| 6.4    | Numeric life          | Maayan      |          |             |
| 7      | Flora                |  Rotem       |          |Supposed to be difficult.<br>I guess it will take a lot of time |
| 7.6    | Layers summary        | M & R       |          |Making sure the game works well|
| 8      | Cloud                 |  Maayan     |          |Possible to add cartoon for the cloud|
| 8.3    | Rain                  | Maayan      |          |             |
| 9      | Endless world         |             |          |             |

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

DESIGN QUESTIONS:
- (M&R On Monday) our layers (background sky, ground, sun and sunHalo, night, trees trunk, trees leaves, avatar, fruits, clouds)
    layer 1: sky (background)
    layer 2: sunHalo
    layer 3: sun
    layer 4: clouds & rain
    layer 5: trees trunks
    layer 6: tree leaves
    layer 7: avatar & fruits & ground
    layer 8: night
- (Maayan) the advantages of Block class instead of just GameObject - onCollision method
- (Rotem) the "create" methods for Night, Sun, SunHalo (create method instead of adding Sun itself)
- (Rotem) how to update the sunHalo location (override update or use addComponent with lambda)?
- (Maayan) showing the energy - how to update it? contain a class or use callback?
- (M&R On Monday) changing in the avatar - how to update other object obout a jump?




## Peace and Love
```
    *****     *****      ,@@@@@@@,
  *     *   *     *   ,@@@@@@/@@,  .oo8888o.
 *       * *       * ,&%%&%&&%,@@@@@/@@@@@@,8888\88/8o
 *        *        *,%&\%&&%&&%,@@@\@@@/@@@88\88888/88'
  *               * %&&%&%&/%&&%@@\@@/ /@@@88888\88888'
   *             * %&&%/ %&%%&&@@\ V /@@' `88\8 `/88'
    *           *  `&%\ ` /%&'    |.|        \ '|8'
     *         *      |o|        | |         | |
      *       *       |.|        | |         | |
       *     *    \/ ._\//_/__/  ,\_//__\/.  \_//__/_
        *   *
         * *
          *
```

## Additional Options
1. 6.6 - Add more animations

## Todo
Before assignment change README.md to README

## Building
- Start by adding DanoGameLab.jar and src to the modules inside Project Structure. 
- Go to File > Project Structure > Modules.
- Click + > JARs or Directories.
- inside DanoGameLab select BOTH src and DanoGameLab.jar.
- Click OK and then another OK to save.
