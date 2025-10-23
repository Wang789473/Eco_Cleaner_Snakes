# 更新后的 README.md（含游戏演示视频）
# Eco Cleaner Snakes 🐍♻️  
A fun 2-player competitive snake game with an environmental twist! Two snakes compete to clean up trash in their ecosystem, promoting awareness about environmental cleanup through engaging gameplay.  


## 🎮 Game Features  
- **2-Player Battle**: Blue snake (WASD controls) vs Red snake (Arrow Key controls) for head-to-head competition.  
- **Environmental Theme**: Collect trash to score points and "clean" the virtual ecosystem, aligning fun with eco-awareness.  
- **Enhanced Visuals**: Snakes have unique designs (patterned bodies, detailed eyes) and vibrant colors for clear differentiation.  
- **Interactive Menus**: Start menu with clear rules, clickable buttons, and game-over screen with winner announcement.  
- **Progressive Difficulty**: Game speed increases naturally as you collect more trash, raising the challenge.  
- **Turbo Boost System**: Strategic speed-up feature for each player to outmaneuver opponents or grab distant trash.  
- **9 Unique Trash Types**: Diverse visual assets for trash items to keep gameplay fresh.  
- **Real-Time Feedback**: Live score tracking + boost cooldown indicators, so players always know their status.  
- **Smooth Controls**: Responsive movement with anti-U-turn logic (no accidental reverse direction) and collision detection.  


## 🎬 Gameplay Demonstration  
A video showing core gameplay (controls, boost usage, trash collection, and game flow) is included in the project folder:  
- File name: `Gameplay demonstration video.mp4`  
- Content: Walkthrough of 1 full game round, highlighting:  
  - How to move and use turbo boosts (V/B keys).  
  - Trash collection and snake growth.  
  - Collision scenarios and winner 


## 🎯 How to Play  

### Basic Controls  
| Player       | Movement Keys       | Turbo Boost Key |
|--------------|---------------------|-----------------|
| Player 1 (Blue Snake) | W (Up) / A (Left) / S (Down) / D (Right) | **V** Key |
| Player 2 (Red Snake)  | ↑ (Up) / ← (Left) / ↓ (Down) / → (Right) | **B** Key |  

> **Note**: Boosts have a 3-second duration and 5-second cooldown—use them strategically!  


### Game Objectives  
1. 🗑️ Collect trash to grow your snake and earn 1 point per trash item.  
2. 🚫 Avoid 3 types of collisions (game ends immediately if any occur):  
   - Wall collision (hitting the map edge)  
   - Self collision (snake hits its own body)  
   - Opponent collision (snake hits the other player’s snake)  
3. ⚡ Use turbo boosts to:  
   - Grab hard-to-reach trash before your opponent.  
   - Escape tight spots or outrun a competing snake.  
4. 🏆 Win by having the highest score when the game ends (the surviving player with more points, or tied if both collide simultaneously).  


### Advanced Strategies  
- Time boosts to end right after grabbing trash—avoid unnecessary speed that increases collision risk.  
- Watch your opponent’s boost cooldown (shown on the scoreboard) to capitalize on their "slow" moments.  
- Prioritize trash near your snake’s path to minimize movement and collision chance.  
- Use boosts sparingly in tight spaces (e.g., near walls or your own body) to avoid mistakes.  


## 🛠️ Technical Requirements  

### Prerequisites  
- Python 3.6 or higher (compatible with most modern Python versions).  
- `tkinter` (usually pre-bundled with Python; no extra install needed for Windows/macOS).  
- `Pillow` library (for image processing): Install via `pip install Pillow`.  


### How to Run the Game  
1. Download or clone the project folder.  
2. Ensure all files are in the same directory (see **Project Structure** below—no missing core files).  
3. Open a terminal/command prompt, navigate to the project folder, and run:  
   ```bash
   python eco_cleaner_snakes.py
   ```  


### Troubleshooting  
- **ModuleNotFoundError: No module named 'PIL'**: Run `pip install Pillow` to install the required image library.  
- **Tkinter not found (Linux)**: Install it via `sudo apt-get install python3-tk` (Debian/Ubuntu) or `sudo dnf install python3-tkinter` (Fedora).  
- **Trash images not loading**: Verify the image filenames match `trash1.png` ~ `trash9.png` (case-sensitive) and are in the same folder as the main script.  


## 🎨 Game Elements  

### Snakes  
- **Blue Snake (Player 1)**: Body color `#3333FF`, head color `#0000AA`, pattern color `#6666FF`—uses WASD + V for boost.  
- **Red Snake (Player 2)**: Body color `#FF3333`, head color `#AA0000`, pattern color `#FF6666`—uses Arrow Keys + B for boost.  
- Both snakes have:  
  - Alternating body patterns (small circles) for visual depth.  
  - White eyes with black pupils (pupil direction matches movement) for clarity.  


### Environment  
- **Background**: Solid green `#88CC88` (simulates a healthy ecosystem).  
- **Trash Spawning**: 4 trash items on the map at once; a new trash item spawns immediately after one is collected (never empty).  
- **Boost Visuals**: Cyan particles (Blue Snake) and Yellow particles (Red Snake) when boosting—clear indicator of active boosts.  


### Game States  
1. **Start Menu**: Green-themed menu with rules, control guide, and "START GAME" button (click or press any key to begin).  
2. **Active Gameplay**: Real-time movement, trash collection, score updates, and boost cooldown bars.  
3. **Game Over Screen**: Shows winner (or tie), final scores, "Press any key to restart" prompt, and "Back to Menu" button.  


## ⚙️ Game Configuration (Customizable in Code)  
Modify these parameters in `eco_cleaner_snakes.py` to tweak gameplay:  

| Parameter          | Purpose                                  | Default Value | Recommendation Range |
|---------------------|------------------------------------------|---------------|----------------------|
| `MAP_WIDTH` / `MAP_HEIGHT` | Adjust the size of the playing field (in blocks) | 35 / 25 | 25-45 (balance between space and focus) |
| `MAX_TRASH_COUNT`   | Number of trash items on the map at once | 4             | 3-5 (more = more chaos) |
| `SPEED`             | Initial game speed (milliseconds per move) | 180 ms        | 150-250 ms (faster = harder) |
| `BLOCK_SIZE`        | Size of each game block (snake segments, trash) | 30 pixels | 25-35 pixels (matches screen size) |
| `BOOST_SPEED`       | Speed during boost (milliseconds per move) | 80 ms         | 60-100 ms (faster than base speed) |
| `BOOST_DURATION`    | How long boosts last (seconds)           | 3.0 sec       | 2-4 sec (avoid too long/short) |
| `BOOST_COOLDOWN`    | Time between consecutive boosts (seconds) | 5.0 sec       | 4-6 sec (balance between strategy and spamming) |  


## 🚀 Turbo Boost System Details  
The boost system adds strategic depth without breaking gameplay balance:  

### How It Works  
1. **Activation**: Press and hold your boost key (V for P1, B for P2) to trigger—speed doubles immediately.  
2. **Duration**: Boosts last 3 seconds, after which speed reverts to the current base speed.  
3. **Cooldown**: After a boost ends, you must wait 5 seconds before using it again (cooldown bar shows progress).  
4. **Visual Cues**:  
   - Active boost: Colored particles around the snake’s head + "🚀Boosting!" text next to your score.  
   - Cooldown: Orange progress bar below your score (turns green when ready).  


## 📁 Project Structure  
```
eco-cleaner-snakes/
├── eco_cleaner_snakes.py    # Main game script (all logic + UI)
├── trash1.png               # Trash image 1 (replaceable with custom assets)
├── trash2.png               # Trash image 2
├── trash3.png               # Trash image 3
├── trash4.png               # Trash image 4
├── trash5.png               # Trash image 5
├── trash6.png               # Trash image 6
├── trash7.png               # Trash image 7
├── trash8.png               # Trash image 8
├── trash9.png               # Trash image 9
├── Gameplay demonstration video.mp4  # Video showing core gameplay
└── README.md                # Project documentation (this file)
```  


## 🎯 Educational Value  
This game blends entertainment with learning by demonstrating:  
- **Environmental Awareness**: Highlights the impact of trash cleanup (each collected item = a "win" for the ecosystem).  
- **Strategic Thinking**: Boost cooldowns and collision risks teach players to plan ahead, not just react.  
- **Healthy Competition**: 2-player mode encourages friendly rivalry while working toward a shared "eco-goal".  
- **Technology for Good**: Shows how software can promote positive messages (sustainability) in an engaging way.  


## 🔧 Customization Ideas  
Want to tweak the game? Try these easy modifications:  

### Easy Tweaks (No Advanced Coding)  
1. **Change Colors**: Modify `SNAKE1_COLOR`/`SNAKE2_COLOR` (and related head/pattern colors) in the "Game Configuration" section.  
2. **Adjust Difficulty**: Increase `MAX_TRASH_COUNT` (more targets) or lower `SPEED` (slower, easier) for new players.  
3. **Add More Trash**: Add new images to the `TRASH_IMAGE_FILES` list (ensure filenames follow `trash10.png`, `trash11.png`, etc.).  

### Advanced Customization (For Developers)  
1. **Add Power-Ups**: Implement special trash items (e.g., "slow opponent" or "extend cooldown") for extra variety.  
2. **Sound Effects**: Add audio for trash collection, boosts, and game over using Python’s `pygame` library.  
3. **Single-Player Mode**: Develop an AI opponent with basic pathfinding (targets nearest trash) for solo play.  
4. **Themed Environments**: Add different backgrounds (e.g., ocean, forest, urban) that switch randomly each game.  


## 🤝 Contributing  
Contributions are welcome! Here’s how to help:  
1. **Report Bugs**: Open an issue with details (e.g., "Boost cooldown not showing" + steps to reproduce).  
2. **Suggest Features**: Share ideas (e.g., "add a timer mode" or "leaderboard for high scores") via issues.  
3. **Submit Improvements**: Fork the repo, make changes, and submit a pull request—follow PEP 8 Python style guidelines.  
4. **Translate**: Add support for other languages (e.g., Spanish, French) by modifying menu/rules text.  


## 📄 License  
This project is open source under the **MIT License**. You can:  
- Use it for personal or commercial purposes.  
- Modify or redistribute it.  
- Credit is not required, but appreciated.  

See the full license text at [MIT License](https://opensource.org/licenses/MIT) for details.  


## 🌟 Future Enhancements  
Planned features for upcoming versions:  
- **Online Multiplayer**: Play with friends remotely via local network or online servers.  
- **Leaderboard System**: Track high scores (per player, per game mode) and save to a file.  
- **Additional Game Modes**: Time attack (collect as much trash as possible in 2 minutes) or survival (no opponent, just avoid self/walls).  
- **Mobile Adaptation**: Touch controls for Android/iOS using `kivy` or `pygame` mobile tools.  
- **Themed Packs**: Seasonal environments (e.g., "beach cleanup" or "forest rescue") with matching trash types.  


## 🎉 Final Note  
Enjoy playing Eco Cleaner Snakes! Every piece of trash collected in the game is a reminder of the small actions we can take to keep our real-world planet clean.  

"Gaming for a greener planet—one snake at a time!" 🌍✨
