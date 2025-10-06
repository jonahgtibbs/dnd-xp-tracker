# dnd-xp-tracker

D&D Experience Tracker
A modern, feature-rich web application for tracking player experience points and levels in Dungeons & Dragons 5th Edition campaigns.
Features

🎮 Track Multiple Players: Support for 1-8 players per session
📊 Progress Bars: Visual progress tracking for each level
🎯 Level-Based XP Awards: Dynamic XP buttons that adjust based on character level
💾 Save/Load Characters: Persistent character roster management
🔊 Sound Effects: Satisfying audio feedback for XP gains and level ups
📱 Responsive Design: Works on desktop, tablet, and mobile devices
🎨 Beautiful UI: Modern glassmorphism design with gradients

Quick Start
Option 1: Use GitHub Pages (Easiest)

Fork this repository
Go to Settings → Pages
Select "main" branch as source
Visit https://yourusername.github.io/dnd-xp-tracker

Option 2: Download and Open Locally

Download index.html
Open it in any modern web browser
Start tracking!

Option 3: Host on Your Server

Clone the repository:

bash   git clone https://github.com/yourusername/dnd-xp-tracker.git

Upload index.html to your web server
Access via your domain

How to Use
Initial Setup

Set the number of players (1-8)
Click "Start Tracking"

During Play

Name Your Players: Click on player names to edit them
Award XP: Click preset buttons based on task type (Task, Achievement, Plan, Roleplay, Explore, Heroism)
Custom XP: Enter custom amounts in the input field and click "Add"
Level Jump: Use the dropdown to set a character to a specific level
Save Characters: Click "Save" to store character progress
Load Characters: Click "Load" to retrieve saved characters

Character Management

Click "Characters" in the top navigation to view all saved characters
Delete characters you no longer need
Load characters into any player slot

XP Award Reference
The app automatically adjusts XP rewards based on character level:
LevelTaskAchievementPlanRoleplayExplorationHeroism12525252550505250250250250500500106006006006001,2001,200151,4001,4001,4001,4002,8002,800202,8002,8002,8002,8005,7005,700
Level Thresholds
Standard D&D 5e level progression:
LevelXP RequiredLevelXP Required101185,000230012100,000390013120,00042,70014140,00056,50015165,000614,00016195,000723,00017225,000834,00018265,000948,00019305,0001064,00020355,000
Technical Details

Framework: React 18
Styling: Tailwind CSS
Storage: Session Storage (persists during browser session)
Audio: Web Audio API
No Build Required: Single HTML file with CDN dependencies

Browser Compatibility

Chrome/Edge: ✅ Full support
Firefox: ✅ Full support
Safari: ✅ Full support
Mobile browsers: ✅ Full support

Privacy
All data is stored locally in your browser's session storage. No data is sent to external servers or tracked in any way.
Contributing
Contributions are welcome! Feel free to:

Report bugs
Suggest features
Submit pull requests

License
MIT License - Feel free to use this for your campaigns!
Credits
Created for D&D enthusiasts who want a modern, streamlined way to track experience points.
Support
If you encounter any issues or have questions:

Check the Issues page
Create a new issue with details about the problem


Happy adventuring! 🐉⚔️🎲
