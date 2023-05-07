Idea - try to create simple turn-based strategy game on Vue3 using ChatGPT.

Stages:
1. Proof of concept 9h
   - [x] Try to create Vue3 board using ChatGPT 2h
   - [x] Add terrain 1h
   - [x] Generate game field 1h
   - [x] Add units and process clicks - move units 2h
   - [x] Add wave algorithm to check moves 2h
   - [x] Make images for units, mountains and towers 1h

2. Adopt for comfortable playing 15h (22h)
   - [x] Add status bar 1h
   - [x] Highlight available moves 1h
   - [x] Add label between turns 1h
   - [x] Add fog of war 2h
   - [x] Adopt UI for mobile device 3h
   - [x] Fix algorithms to enable playing on the large field (50x50) 2h
   - [x] Add primitive computer AI 5h
   - [ ] (Add more players) 1h
   - [ ] (Improve AI) 5h
   - [ ] (Store current progress in browser local storage) 1h

3. Make multiplayer 8h (11h)
   - [ ] Create schema of client-server interaction 1h
   - [ ] Make server part on Python - process requests 3h
   - [ ] Rewrite front - send requests to backend 1h
   - [ ] Rewrite methods from JS to Python 3h
   - [ ] (Make game rooms) 3h

4. Beautify game 20h
   - [ ] Create nice images for game 3h
   - [ ] Make convenient UI 5h
   - [ ] Add animation 3h
   - [ ] Show enemies moves 3h
   - [ ] Add scaling 5h
   - [ ] Scroll the screen to the current unit 1h

5. Infrastructure improvements 11h
   - [ ] Improve level generation algorithm - make the level linked 4h
   - [ ] Enable to save levels 2h
   - [ ] Create level editor 5h

6. Add more complicated rules and ability to setup them 10h
   - [ ] Undo move 1h
   - [ ] Don't allow units to move out of visible zone 1h
   - [ ] Limit of number of units 1h
   - [ ] Unit's radius inversely proportional to it's speed 1h
   - [ ] Let the units die after number of turns (life limit) 1h
   - [ ] Make the life limit inversely proportional to unit's speed 1h
   - [ ] Let the units evolve (speed increasing each turn, after 10 - 1 or death) 1h
   - [ ] Each tower produces specified type of units 1h
   - [ ] Towers evolve - each turn increase the type of units they produce 1h
   - [ ] All the towers produce the same units (each time different - like astrologists declared) 1h

7. Add game elements 17h
   - [ ] Portals 2h
   - [ ] Towers producing win points 1h
   - [ ] Observation towers 2h
   - [ ] Towers or units with ability to create mountains (or different type of blocks) 3h
   - [ ] Towers or units with ability to destroy mountains (or different type of blocks) 3h
   - [ ] Units that may pull blocks 3h
   - [ ] Bombs (boom after specified number of turns, kill all units in the radius) 3h