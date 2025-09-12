This guide will help you install Scribe Engine, create your first project, and understand the basic concepts.

## Installation

### Option 1: Prebuilt Executable (Recommended)
1. Download the latest Scribe Engine executable from the [releases page]
2. Run the executable - no installation required
3. The integrated IDE will launch automatically

### Option 2: From Source (Advanced Users)
```bash
git clone [repository-url]
cd ScribeEngine
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python3 gui_launcher.py
```

## First Launch

When you first launch Scribe Engine, you'll see the startup screen with options to:

- **Create New Project**: Start a fresh game project
- **Open Existing Project**: Load a project you've already created
- **Settings**: Configure project root directory and preferences

*[Screenshot: Startup screen showing the three main options]*

## Creating Your First Project

1. Click **"Create New Project"** from the startup screen
2. Enter your project details:
   - **Project Name**: The name of your game (will become the folder name)
   - **Game Title**: The displayed title in your game
   - **Author**: Your name or studio name
   - **Starting Passage**: The first passage players will see (default: "start")

*[Screenshot: New project creation form with sample data filled in]*

3. Choose project features:
   - **Use Default Player Object**: Enables a built-in player with health, energy, and inventory
   - **Enable Navigation Menu**: Shows save/load buttons and navigation
   - **Enable Custom Theme**: Allows CSS customization

4. Click **"Create Project"** to generate your new game

## Understanding the Project Structure

Once created, your project contains these files:

```
MyGame/
├── project.json         # Project configuration and metadata
├── start.tgame          # Your main story file
├── systems.py           # Empty python file ready for custom logic
├── custom.css           # Empty CSS file ready for custom styling
├── assets/              # Images, sounds, and other media
└── saves/               # Player save files (generated at runtime)

```

### project.json
Contains your game's configuration:
```json
{
    "title": "My Adventure Game",
    "author": "Your Name",
    "start_passage": "start",
    "icon_path": "assets/icon.png",
    "debug_mode": false,
    "features": {
        "use_default_player": true
    },
    "nav": {
        "enabled": true,
        "position": "horizontal"
    },
    "theme": {
        "enabled": true,
        "use_engine_defaults": true
    }
}
```

**Key Configuration Fields:**
- `icon_path`: Relative path to your game's icon (PNG, JPG, ICO, etc.)
- `debug_mode`: Enable debug features during development
- Other fields control features, navigation, and theming

### .tgame Files
These contain your story content using Scribe Engine's format. The basic structure:

```
:: start
Welcome to my adventure game! 

You find yourself standing at the entrance to a mysterious cave.

[[Enter the cave->cave_entrance]]
[[Walk away->forest_path]]

:: cave_entrance
The cave is dark and foreboding...

:: forest_path
You walk back into the peaceful forest...
```

## The Integrated Development Environment

After creating a project, you'll enter the main IDE interface with several key areas:

*[Screenshot: Full IDE interface with areas labeled]*

### 1. Header Bar
- **Project name and path**: Shows current project
- **Theme toggle**: Switch between dark and light modes
- **Open in Browser**: Test your game in a separate browser window
- **Preview Toggle**: Show/hide the game preview panel
- **Build**: Create a standalone executable of your game
- **Project Actions**: Reset game state or close project

### 2. Sidebar
- **Files Tab**: Browse and manage your story files, logic files, CSS, and assets
- **Settings Tab**: Modify project configuration

### 3. Editor Panel
- **Syntax highlighting**: Color-coded .tgame syntax
- **Font size controls**: Adjust editor text size
- **Save button**: Save current file (also Ctrl+S)

### 4. Preview Panel
- **Live preview**: See your game as you edit
- **Debug terminal**: View current game state and variables
- **Resizable**: Drag the divider to adjust panel sizes

## Writing Your First Passage

Let's edit the default `start.tgame` file:

1. Click on **"start.tgame"** in the Files tab
2. Replace the content with:

```
:: start
{$ player.name = "Adventurer" $}
Welcome to the Crystal Caves, {{player.name}}!

You have {{player.health}} health and {{player.energy}} energy.

Your adventure begins at the mouth of an ancient cave system. Strange blue crystals embedded in the walls pulse with magical energy.

What do you choose to do?

[[Examine the crystals->examine_crystals]]
[[Enter the cave immediately->cave_entrance]]
[[Rest before exploring->rest_area]]

:: examine_crystals
{$ player.energy -= 5 $}
You study the crystals closely. They seem to respond to your touch, glowing brighter as you approach.

{$ knowledge_gained = True $}
You've learned something important about these crystals!

Energy: {{player.energy}}/100

[[Enter the cave with this knowledge->cave_entrance]]
[[Continue examining->examine_more]]

:: cave_entrance
{% if knowledge_gained %}
Thanks to your earlier study, you notice the crystals form a pattern that lights your way.
{% else %}
The cave is dark and you stumble forward blindly.
{% endif %}

[[Continue deeper->deeper_cave]]

:: rest_area
{$ player.energy = 100 $}
You take a moment to rest and gather your strength.

Energy restored to {{player.energy}}!

[[Now enter the cave->cave_entrance]]

:: examine_more
{$ player.energy -= 3 $}
You discover the crystals contain ancient runes!

[[Use this knowledge in the cave->cave_entrance]]

:: deeper_cave
The adventure continues...

[[Start over->start]]
```

3. Save the file (Ctrl+S)
4. Watch the preview panel update automatically

## Key Concepts Demonstrated

This simple example shows several important Scribe Engine concepts:

1. **Passages**: Defined with `:: passage_name`
2. **Python Code**: `{$ ... $}` for logic and variable assignment
3. **Template Rendering**: `{{variable_name}}` to display values
4. **Links**: `[[Display Text->target_passage]]` for navigation
5. **Conditional Content**: `{% if condition %}...{% endif %}` blocks
6. **Player Object**: Built-in player with health, energy, and custom properties
7. **State Persistence**: Variables maintain their values across passages

## Testing Your Game

The preview panel shows your game in real-time. You can:

- Click links to navigate between passages
- Watch the debug terminal show state changes
- See Python variables update as you play
- Test different paths through your story

## Next Steps

Now that you have a basic game running, you can:

1. Add more passages and create branching storylines
2. Learn about [Game Structure and Syntax](02-Game-Structure-and-Syntax.md)
3. Explore [Python in Passages](03-Python-in-Passages.md) for complex logic
4. Customize the appearance with [Theming and Styling](05-Theming-and-Styling.md)

## Common Beginner Questions

**Q: Can I have multiple .tgame files?**<br>
A: Yes! Organize large games across multiple files and folders. All passages are available regardless of which file they're in.

**Q: How do I save my progress as a player?**<br>
A: The built-in navigation menu includes Save/Load buttons when enabled in project settings.

**Q: Can I test my game outside the IDE?**<br>
A: Yes! Use the "Open in Browser" button to test in a separate window, or build a standalone executable.

**Q: What if I make a syntax error?**<br>
A: The preview panel will show error messages, and the debug terminal displays detailed information.

**Q: How do I distribute my finished game?**<br>
A: Use the "Build" button to create a standalone executable, or see [Advanced Features](07-Advanced-Features.md) for web deployment options.

---

Continue to [Game Structure and Syntax](02-Game-Structure-and-Syntax.md) to learn more about the .tgame format.
