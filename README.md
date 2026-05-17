# CS-4455-Final-Game
Final Game: Saturday Detention by Valentina Garcia, Aaron Hung, Ryan Seo, Karsten Richardson, Lekhya Adari

Video Trailer: https://gatech.box.com/shared/static/t0fn2n63jxxu4xsy82xcbk59bawidfhl.mp4

Assets Used: 
-https://assetstore.unity.com/packages/3d/props/interior/qa-books-115415
-https://assetstore.unity.com/packages/3d/environments/school-assets-146253
-https://assetstore.unity.com/packages/3d/environments/chemistry-lab-items-pack-220212
-https://assetstore.unity.com/packages/3d/environments/morgue-room-pbr-65817 (brain model)
-https://assetstore.unity.com/packages/3d/characters/humanoids/3d-characters-zombie-city-streets-lowpoly-pack-lite-277409 (zombie)

Assets Used with Scripts:
Request to use these assets. For the first one listed, we only used the model's material/skin. Not the actual model or any code. For the second one listen, we used the model's model and animation, but created a completely new movement script called PlayerController.cs.
-https://assetstore.unity.com/packages/3d/characters/humanoids/fantasy/character-pack-zombie-sample-131604 (skin only)
-https://assetstore.unity.com/packages/3d/characters/humanoids/character-pack-free-sample-79870

How To Play:
ROOM 0 (Tutorial):
1. Player can move around Lab area freely (can not move through objects of course)
2. Objective: Become familiar with the items and enemies in the game
	- The ROBOT zombie moves around the room by tracking the "brain" way points (this zombie will not hurt the player, solely for observing)
3. Player can also collect items by colliding with them
	- Items give the player powerups: speed (only speed pickups for the tutorial)
4. There is a computer in the far corner of the room, go to it to read about controls. Walk away or press E to exit the view.
5. The computer allows you to enable the ROBOT zombie and spawn SPEED items
6. To enable the zombie press 1, p, and g. The disable the zombie press 1, p, and g again.
7. To spawn an item press 2, p, and g. Revisit the computer screen to spawn it again. To stop spawning press 2, p, and g again.
8. Walk through the door to leave and return to the main menu

ROOM 1:
1. Player can move around Lab area freely (can not move through objects of course)
2. Objective: Solve the puzzle to melt the ice and get the key to the door while avoiding Zombie before time runs out
	- The zombie moves around the room by tracking the "brain" way points and if the player enters the red circle, the
	zombie damages the players health.
3. Player can also collect items by colliding with them
	- Pressing 'I' allows player to be able to view their current inventory. 
	- Items give the player powerups: health and speed
4. There are black "oil spills" around the room as well that slow the player down
5. Player can not go through door to other room until they have solve the puzzle / obtain the frozen key
6. Move towards the lab table with the test tubes and flask
	- This triggers the puzzle zone so the player can better interact and solve the puzzle
	- By pressing any number 1-8 on the keyboard, the player is able to select a specific test tube to use
	- The player can see the liquid present in the selected tube on the top right corner of screen.
	- The player can press 'P' to pour the solution into the empty flask
	- After the player creates their mixture (Correct Mixture: in order, select and pour test tubes 1, 3, and 4) they
	can press 'G' to pour their solution onto the ice cube.
	- If the solution is correct, the ice will melt and the player has solved the puzzle / obtained the key
	- If the solution is incorrect, a hint is given to the player. A total of five hints are given before the answer is
	full revealed.
	- After the ice melts, the camera automatically switches back to the full room view
7. The player can now move towards the door and go through it to enter the library.
8. Once they have unlocked a door they can move freely through it to access the previous room as well!

ROOM 2:
1. Player can move around Library area freely as well.
2. The library room also contains collectible items with power ups and "oil spills" as well
3. Objective: find the papers around the room and solve the puzzle to unlock the door to escape.
4. There are 6 papers on the floor around the room, the player can walk on top of them and press 'E' to read
the text on the papers. 
	- After the player reads a paper, the text enters the inventory and the player can reread the text just by 
	pressing 'I' to view the inventory, they do not need to go back to the papers.
5. After finding and reading all 6 papers, the player must go to the bookshelf near the exit door. Once the player
enters the bookshelf area, a new camera view is triggered.
6. The player can select a book pressing any number 1-6 on the keyboard. The player can press 'P' to pull the book.
	- The player must pull all 6 books in a specific order based on the papers on the floor in order to unlock the door.
7. Once the player solves the puzzle, the camera view automatically switches back. The door is now unlocked and they can 
walk through to go to the win screen / restart the game.


Known Problems:
- Still working on our 3D model for our player character- Learning how to use Blender.
- We are currently getting messages that say "No audio player in scene" despite having one after the ice melts and the
camera switches back to the full room view. 
- Audio stops playing after ice melts and camera switches.
- After the player walks through the door to library, when they walk back through to the lab, their character disappears
- Player does not know how to obtain the correct mixture, the in game instructions will be expanded to include clues
- The challenge is not very challenging, the test tubes will be spread across the room so the player has to search
for them and the number of zombies will increase.
- Pressing ESC (pause button) after dying allows the player to move again
- After restarting or completing the game, the timer has buggy behavior. Sometimes the timer does not restart and will remain at 0. Other times the timer will count down while in the tutorial stage.

Team Contributions

Valentina Garcia
- Worked on the layout of the Room1Lab and Room2Library scenes, including scaling objects and adjusting their positions.
- Added assets such as lab materials, books, tables, and a whiteboard with instructions for the main player in Room1Lab.
- Added books, bookshelves, lockers, tables, and the main bookshelf with animated books in Room2Library.
- Improved the visual design. Since I imported different assets with different color pallets, I adjusted base maps, textures and materials to create a more uniform design across the scenes.
- Implemented book animations.
- Implemented the book puzzle interaction in Room2Library, including pull mechanics and the book sequence.
- Added a camera trigger for the bookshelf so the camera switches to a focused view when the player approaches the bookshelf puzzle, similar to Room1Lab.
- Fixed and configured doors and spawn points across Room1Lab and Room2Library to ensure correct transitions and correct position of the player.
- Created the Win Scene that displays after the player completes the puzzle from Room2Library.
- Designed and implemented puzzle clues (papers) throughout Room2Library, including camera triggers on each paper.
- Created logic to add papers to the player's inventory after visited.
Scripts Added/Edited:
	- BookInteraction, BookManager, BookPull, PaperInteraction, WinScreen, Room2Door, CameraManager, GameStateManager, GameHUD

Aaron Hung
- Implemented character movement
- Added scene teleportation and scene change
- Added a extra camera in Room1Lab scene to separate player and puzzle camera
- Added library door and scene change from Room1Lab to Room2Library
- Added the trigger zone to access the puzzle for Room1Lab
- Added the character model and animations to game
Scripts Added/Edited: 
	- CameraManager, DoorTeleporter, PlayerMovement, PlayerSpawn, PuzzleTriggerZone, SceneSpawnManager, PlayerController

Ryan Seo
- Implemented game menu screen, instruction screen, pause menu screen, and inventory screen
- Built core game flow: pause, restart, start, quit
- Implemented item pickup system — player can press E to pick up items scattered around the map
- Implemented player inventory: press I to view collected items
- Inventory and timer reset properly when the game is restarted
- Added timer display in the top-left corner of the HUD
- Implemented Game Over and Win screens with restart to menu functionality
- Added scene transition fade effects between rooms
- Added in-game objective text on the HUD that updates based on game state
- Added credits screen toggle in the main menu
- Designed and implemented oil spill hazards (slow player + slip sound)
- Extended Collectible system to support power-up types — pickups can restore health or grant temporary speed boosts
- Implemented physics-based sound feedback on environmental objects (chairs play sound when nudged)
- Patched player movement script to support speed modifiers from oil spills and power-ups

Scripts added/edited: InventoryManager, GameStarter, GameHUD, Collectable, CollectableItem, GameQuitter, PauseMenuToggle, 
GameOverManager, WinTrigger, SceneTransition, OilSpill, PowerUpCollectible, PhysicsSound, CreditsToggle, HealthTextLogic, PlayerSpawn, SimpleSampleCharacterControl

Karsten Richardson
- Implemented the Zombie AI object, UI Design, Music and sound design, Tutorial room, Start menu, Restart menu
- The Zombie AI uses a similar AI state machine for Milestone 4. There are invisible waypoints around the map that the 
Zombie navigates. If the Zombie spots the player while navigating to the waypoint (using collision detection), the zombie starts 
the chase the player. The zombie will continue to chase the player until the player gains enough distance away from the 
zombie or until the zombie loses interest (random timer when the zombie will stop). At that point, the zombie will continue to navigate its waypoints. The zombie idles at waypoints
- Additionally, I implemented a health system. The player loses health when they collide with the Zombie. The lower the player's health, the less damage they take for dynamic difficulty. 
- Assets Implemented/Updated: ZombieAIRoot, TeacherZombie, Student, Health Text, BrainWaypoint, MenuCanvas, PauseCanvas, SceneController, BackgroundMusic, RandomHorrorNoisePlayer, AudioSourceButtons, (all Restart Menu assets), (all WinScreen assets), LockerManager, ZombieSpawner
- Scripts Updated: Health Text Logic, PlayerManager, AIZombieA, VelocityReporter, ZombieChaser, BrainWaypoint, CreditsToggle, HorrorNoise, LockerManager, SceneFade, SceneTransition, StartMenu, StartButtonSounds, TableWaypoint, TutorialWarning, WinScreen, ZombieSkin, ZombieSpawner, HitDetection, ZombieDetection

Lekhya Adari
- Implemented chemical pouring animations with sound effects, solution check Logic, and selection UI
- Created and updated Ice Melt animation triggered by Solution Check
- Modified doorway transition to only allow player through if they completed the challenge
- Added background music to game menu Scene
- Added box colliders to environments objects (tables, chairs, etc), in room 1 and room 2
- Updated texture on player model
- Added and updated UI instructions for player to view in room 1 and room 2
- Increased the size of room 1 and room 2
- Found and modified the mesh filters of the collectible items so they resembled real life objects
- Added UI hints to the puzzles in room 1 and room 2
- Updated timer so it counts down
- Changed camera view to follow player and clamped the view to room boundaries so it never goes outside the walls.
Scripts Added / Edited:
	- Flask Manager, LabInteraction, PourLiquid, AnimSound, BG Music, GameStateManager, BookManager, CameraController,
	Room2Door, GameHUD


IN DEPTH RUBRIC POINTS
(WHAT TO OBSERVE TO SEE RUBRIC POINTS)

1. 3D Game Feel (Restart button in pause menu - ESC, Success/failure communicated when puzzle answer is submitted (either give hint or give key))
2. Precursors to Fun Gameplay (Objective UI text, Interesting choices: moving brain waypoints, Consequences: when to run into an item to use it, player choices affect zombie movement, balance game while also progressing difficulty by increasing zombies over time while also giving hints, timer is threat of punishment)
3. 3D Character Movement (root motion, animation, sounds, tutorial to teach controls, camera always shows character)
4. 3D World (Physical boundaries, physics interactions with oil spill and brain waypoints and chairs, many audio sounds of world- brain, chair, oil)
5. NPC (Multiple states of eating, walking, chasing player; root motion and humanoid, animations and sounds for realism, fair to escape if use items and resources)
6. Polish (horror/zombie GUI style, pause menu with ability to quit, environment acknowledges player through 3D sounds, color scheme, no known way to escape border)
7. Bonus
