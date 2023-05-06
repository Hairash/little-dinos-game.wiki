Idea - try to create simple turn-based strategy game on Vue3 using ChatGPT.

Stages:
1. Proof of concept
   - [ ] Try to create Vue3 board using ChatGPT
   - [ ] Add terrain
   - [ ] Generate game field
   - [ ] Add units and process clicks - move units
   - [ ] Add wave algorithm to check moves
   - [ ] Make images for units, mountains and towers

2. Adopt for comfortable playing
   - [ ] Add status bar
   - [ ] Highlight available moves
   - [ ] Add label between turns
   - [ ] Add fog of war
   - [ ] Adopt UI for mobile device
   - [ ] Fix algorithms to enable playing on the large field (50x50)
   - [ ] Add primitive computer AI
   - [ ] (Add more players)
   - [ ] (Improve AI)
   - [ ] (Store current progress in browser local storage)

3. Make multiplayer
   - [ ] Create schema of client-server interaction
   - [ ] Make server part on Python - process requests
   - [ ] Rewrite front - send requests to backend
   - [ ] Rewrite methods from JS to Python
   - [ ] Make game rooms

4. Beautify game
   - [ ] Create nice images for game
   - [ ] Make convenient UI
   - [ ] Add animation
   - [ ] Show enemies moves
   - [ ] Add scaling
   - [ ] Scroll the screen to the current unit

5. Infrastructure improvements
   - [ ] Improve level generation algorithm - make the level linked
   - [ ] Enable to save levels
   - [ ] Create level editor

6. Add more complicated rules and ability to setup them
   - [ ] Undo move
   - [ ] Don't allow units to move out of visible zone
   - [ ] Limit of number of units
   - [ ] Unit's radius inversely proportional to it's speed
   - [ ] Let the units die after number of turns (life limit)
   - [ ] Make the life limit inversely proportional to unit's speed
   - [ ] Let the units evolve (speed increasing each turn, after 10 - 1 or death)
   - [ ] Each tower produces specified type of units
   - [ ] Towers evolve - each turn increase the type of units they produce
   - [ ] All the towers produce the same units (each time different - like astrologists declared)

7. Add game elements
   - [ ] Portals
   - [ ] Towers producing win points
   - [ ] Observation towers
   - [ ] Towers or units with ability to create mountains (or different type of blocks)
   - [ ] Towers or units with ability to destroy mountains (or different type of blocks)
   - [ ] Units that may pull blocks
   - [ ] Bombs (boom after specified number of turns, kill all units in the radius)