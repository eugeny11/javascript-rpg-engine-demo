# Pizza Legends – JavaScript RPG Demo

A browser-based, top-down, 2D role-playing game prototype built with **vanilla JavaScript**, **HTML5 Canvas**, and CSS.

This portfolio learning project explores the architecture of a traditional RPG: grid-based exploration, character animation, scripted interactions, dialogue, turn-based battles, and persistent game state. It is based on the Pizza Legends JavaScript RPG learning project rather than presented as an original commercial game.

![Pizza Legends title screen with New Game and Continue Game options](https://github.com/eugeny11/javascript-rpg-engine-demo/blob/main/images/img_1.jpg)

## Features

### Overworld Exploration

The player explores tile-based environments, interacts with characters, and encounters scripted events.

![Overworld exploration in the kitchen, with the player HUD and NPCs](https://github.com/eugeny11/javascript-rpg-engine-demo/blob/main/images/img_2.jpg)

The overworld system includes:

- Grid-based movement and directional sprite animations.
- Collision checks against map walls, occupied positions, and intended character positions.
- NPC behavior sequences and environment interactions.
- A player-centered camera and layered map rendering.
- A HUD displaying character and team information.

### Dialogue and Cutscenes

NPC interactions and map triggers can initiate scripted sequences of dialogue, character movement, battles, and story progression.

![NPC dialogue and a scripted encounter on the street](https://github.com/eugeny11/javascript-rpg-engine-demo/blob/main/images/img_3.jpg)

The event system supports:

- Gradually revealed text messages.
- Character movement and facing logic.
- Sequential cutscene execution.
- Conditional dialogue using story flags.
- Interaction and footstep triggers.

### Turn-Based Battle System

The game includes a separate turn-based combat interface, where the player's pizza team encounters opposing combatants.

![Turn-based battle featuring the player and opposing pizza combatants](https://github.com/eugeny11/javascript-rpg-engine-demo/blob/main/images/img_4.jpg)

Battle features include:

- Turn management and action selection.
- Health, experience, level, and status tracking.
- Damage, recovery, status effects, and battle animations.
- Consumable items and combatant replacement.
- Victory detection and updates to player progress.

### Map Transitions

Players can move between interconnected locations, including outdoor streets and indoor environments. Map-specific data defines characters, collision boundaries, and event triggers.

![Outdoor map with buildings and NPCs](https://github.com/eugeny11/javascript-rpg-engine-demo/blob/main/images/img_5.jpg)

Transition functionality includes:

- Loading map configurations and their image layers.
- Setting the player's entry position and direction.
- Mounting map-specific game objects.
- Scripted scene transitions with fade effects.

![Indoor restaurant environment with characters and layered scenery](https://github.com/eugeny11/javascript-rpg-engine-demo/blob/main/images/img_6.jpg)

### Save and Load System

Game progress is saved locally in the browser using the **LocalStorage API**. The title screen offers a Continue Game option when a save file is available.

Saved data includes:

- Current map, player position, and facing direction.
- Collected pizzas, active team lineup, and character progression.
- Inventory items.
- Story progress flags.

The project also includes a pause menu, team management, and a basic pizza creation system.

## Technical Architecture

### Game Loop

The overworld uses `requestAnimationFrame` and a time accumulator to schedule game-loop steps with a target rate of 60 updates per second.

The loop is responsible for:

- Processing directional input.
- Updating game objects and movement.
- Clearing and redrawing the canvas.
- Rendering map layers and animated sprites.
- Suspending and resuming overworld updates when the pause menu is used.

### Game Objects and Sprites

The object-oriented design separates shared game-object behavior from specific object types.

- `GameObject` defines shared position, direction, sprite, and behavior-sequence properties.
- `Person` extends the base class with movement, interaction, and animation behavior for the player and NPCs.
- `PizzaStone` extends the base class with a story-dependent crafting interaction.
- `Sprite` manages image loading, animation frames, and drawing relative to the camera.

### Event-Driven Interactions

`OverworldEvent` coordinates scripted movement, dialogue, battles, map changes, and story-state updates. Promise-based event completion allows cutscenes to execute in sequence.

Custom DOM events signal completed movement, completed standing behaviors, and changes to player state. This connects the event, character, and UI systems.

### Battle Architecture

The battle subsystem is separated into dedicated classes for combatants, battle events, team display, action and replacement menus, animations, and turn coordination.

`TurnCycle` manages the transition between player and enemy turns, while `BattleEvent` executes individual actions and their state changes.

Game content, including available pizzas, actions, and enemies, is defined separately from the main battle classes.

### Rendering Pipeline

The overworld combines HTML5 Canvas rendering with DOM-based menus, messages, and HUD components.

The canvas draws:

1. Lower map image layer.
2. Game-object sprites.
3. Upper map image layer.

Objects are updated in Y-coordinate order, while the separate lower and upper map layers provide visual layering around characters.

## Technologies

- JavaScript (ES6+ classes, Promises, async/await, DOM events)
- HTML5 Canvas
- HTML and CSS
- LocalStorage API
- Browser-native animation and input APIs

No external JavaScript framework or game engine is required. The interface uses a web font loaded from Google Fonts.

## Project Structure

```text
index.html          Game entry point and script loading
init.js             Application initialization
Overworld.js        Game loop, input integration, and map management
OverworldMap.js     Map configurations, collisions, and cutscene triggers
OverworldEvent.js   Scripted event execution
GameObject.js       Base game object class
Person.js           Player and NPC movement
PizzaStone.js       Interactive crafting object
Sprite.js           Sprite animation and rendering
DirectionInput.js   Directional keyboard input
KeyboardMenu.js     Reusable selection menus
TextMessage.js      Dialogue interface
RevealingText.js    Progressive text rendering
SceneTransition.js  Map transition effects
TitleScreen.js      New Game and Continue Game screen
PauseMenu.js        Pause and save interface
CraftingMenu.js     Pizza creation menu
Progress.js         Save/load functionality
Hud.js              Player status display
Battle/             Combatants, actions, menus, and turn cycle
Content/            Pizza, action, and enemy definitions
State/              Player state and team lineup
images/             Map artwork, sprites, and screenshots
styles/             Game and interface styles
```

## Running the Project

Clone the repository:

```bash
git clone https://github.com/eugeny11/javascript-rpg-engine-demo.git
cd javascript-rpg-engine-demo
```

Serve the project from a local static web server, for example VS Code Live Server or:

```bash
npx serve .
```

Open the local address displayed by the server. No build process is required for the game itself.

### Controls

| Control | Action |
| --- | --- |
| Arrow keys or WASD | Move the player |
| Enter | Interact with the object or NPC in front of the player; advance dialogue |
| Escape | Open or close the pause menu |
| Up/down arrow keys | Navigate menu options |

The demo is primarily designed for desktop browsers. Basic touch controls and viewport scaling are present, but mobile and tablet usage is not fully refined.

## Learning Goals and Project Status

This learning prototype demonstrates:

- Game-loop design and canvas rendering.
- Object-oriented JavaScript and class inheritance.
- Event-driven programming and asynchronous sequences.
- State management across gameplay and UI systems.
- Separation of game content from runtime behavior.
- Browser-based persistence and keyboard input.

Possible extensions include additional locations, more advanced inventory and character progression, expanded opponent behavior, audio, and multiple save slots.

The project is a technical demonstration, not a finished commercial game.

## Author and Credits

Portfolio implementation and presentation: **Eugeny Iakovlev**.

Original Pizza Legends concept and JavaScript RPG tutorial series: [Drew Conley – Pizza Legends RPG](https://www.coopmode.dev/series/pizza-legends-rpg).

The original game concept and tutorial artwork are not presented as independently authored assets.

Portfolio: [nemeton-webportals.co.rs/portfolio/](https://nemeton-webportals.co.rs/portfolio/)

GitHub: [github.com/eugeny11](https://github.com/eugeny11)
