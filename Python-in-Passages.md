This guide covers Python techniques for creating game mechanics, progressing from simple in-passage logic to complex systems using custom .py files.

## Understanding the Execution Environment

### Sandboxed Environment
Python code in passages runs in a secure, sandboxed environment that:
- Has access to game state and player objects
- Can import most standard Python modules
- Cannot access the file system or network for security
- Maintains state across passage transitions

### Available Modules
Common Python modules you can use:
```python
import random      # For dice rolls, random events
import math        # Mathematical functions
import datetime    # Date and time operations
import re          # Regular expressions
import json        # JSON parsing (for complex data)
```

### Global Scope Persistence
Variables created in passages persist throughout the game session:

```
:: start
{$ 
# These variables are available in all future passages
game_start_time = datetime.datetime.now()
total_enemies_defeated = 0
visited_locations = []
$}

:: some_later_passage
{$ 
# These variables are still available
time_played = datetime.datetime.now() - game_start_time
visited_locations.append('ancient_ruins')
$}

You've been playing for {{time_played.seconds}} seconds.
Locations visited: {{len(visited_locations)}}
```

## When to Use Passages vs. Custom .py Files

### Progression of Complexity

As your game grows, you'll naturally progress through these stages:

1. **Simple Logic (In Passages)**: Basic calculations, variable assignments, simple conditions
2. **Moderate Complexity (In Passages)**: Short functions, basic systems, prototyping
3. **Complex Systems (Custom .py Files)**: Reusable components, large systems, team development

### In-Passage Python: Good For
- **Quick calculations**: `{$ damage = player.strength * 2 $}`
- **Simple conditionals**: `{$ success = random.randint(1, 20) >= 15 $}`
- **Prototyping systems**: Testing ideas before moving to .py files
- **Passage-specific logic**: One-time calculations that won't be reused

### Custom .py Files: Better For
- **Reusable functions**: Combat calculations used across multiple passages
- **Complex systems**: Inventory management, quest tracking, NPC behavior
- **Data structures**: Custom classes, large data sets
- **Team development**: Shared code that multiple people work on

### Auto-Discovery of .py Files

**Important**: Scribe Engine automatically discovers and loads all .py files in your project. You don't need to import them manually - functions and classes are immediately available in all passages.

```
MyGame/
├── combat_system.py     # Automatically loaded
├── quest_manager.py     # Automatically loaded  
└── story.tgame          # Can use functions from both .py files
```

## Starting Simple: In-Passage Logic

Begin with simple logic directly in passages to prototype and test ideas quickly.

### Working with Random Events

#### Basic Randomization
```
:: random_encounter
{$- 
import random

encounter_type = random.choice(['merchant', 'bandit', 'wild_animal', 'nothing'])
-$}

{% if encounter_type == 'merchant' %}
A friendly merchant approaches with goods to sell.
[[Trade->merchant_encounter]]

{% elif encounter_type == 'bandit' %}
A bandit jumps out from behind a tree!
[[Fight->bandit_combat]]
[[Run away->escape_attempt]]

{% elif encounter_type == 'wild_animal' %}
You spot a wild deer grazing peacefully.
[[Approach carefully->deer_interaction]]

{% else %}
The path is quiet and peaceful.
{% endif %}

[[Continue on your way->forest_path]]
```

#### Weighted Random Events
```
:: treasure_chest
{$- 
import random

# Weighted probabilities
treasure_weights = [
    ('gold', 40),      # 40% chance
    ('weapon', 25),    # 25% chance
    ('potion', 20),    # 20% chance
    ('artifact', 10),  # 10% chance
    ('trap', 5)        # 5% chance
]

# Select based on weights
total_weight = sum(weight for item, weight in treasure_weights)
roll = random.randint(1, total_weight)

cumulative = 0
treasure_type = 'gold'  # fallback
for item, weight in treasure_weights:
    cumulative += weight
    if roll <= cumulative:
        treasure_type = item
        break
-$}

You open the chest and find...

{% if treasure_type == 'gold' %}
{$ 
gold_amount = random.randint(10, 50)
player.gold += gold_amount
$}
{{gold_amount}} gold pieces! Your total: {{player.gold}}

{% elif treasure_type == 'weapon' %}
{$ player.inventory.append('Magic Sword') $}
A gleaming magic sword!

{% elif treasure_type == 'trap' %}
{$ player.health -= 15 $}
A poison dart trap! You lose 15 health.
{% endif %}
```

### Complex Data Structures

#### Dictionaries for Game Systems
```
:: skill_system_init
{$- 
# Initialize player skills if not already done
if 'skills' not in player.__dict__:
    player.skills = {
        'combat': 1,
        'magic': 1,
        'stealth': 1,
        'diplomacy': 1,
        'crafting': 1
    }

# Skill experience tracking
if 'skill_exp' not in player.__dict__:
    player.skill_exp = {skill: 0 for skill in player.skills}
-$}

**Character Skills:**
{% for skill, level in player.skills.items() %}
**{{skill.title()}}**: Level {{level}} ({{player.skill_exp[skill]}}/{{level * 100}} XP)
{% endfor %}
```

#### Lists for Inventory Systems
```
:: advanced_inventory
{$- 
# Advanced inventory with item objects
if 'inventory' not in player.__dict__:
    player.inventory = []

# Item class definition
class Item:
    def __init__(self, name, item_type, value, properties=None):
        self.name = name
        self.type = item_type
        self.value = value
        self.properties = properties or {}
    
    def __str__(self):
        return self.name

# Add some items
if len(player.inventory) == 0:
    player.inventory.extend([
        Item("Iron Sword", "weapon", 50, {"damage": 10, "durability": 100}),
        Item("Health Potion", "consumable", 25, {"heal_amount": 50}),
        Item("Lockpick", "tool", 15, {"uses": 10})
    ])
-$}

**Inventory:**
{% for item in player.inventory %}
- **{{item.name}}** ({{item.type}}) - Value: {{item.value}}
  {% if item.type == 'weapon' %}
  Damage: {{item.properties.damage}}, Durability: {{item.properties.durability}}
  {% elif item.type == 'consumable' %}
  Heals: {{item.properties.heal_amount}} HP
  {% endif %}
{% endfor %}
```

### Prototyping Reusable Functions (In-Passage)

When you find yourself repeating code, you can define functions within passages to test concepts:

#### Quick Function Prototyping
```
:: combat_prototype
{$- 
# Prototype reusable functions - good for testing ideas
def calculate_damage(attacker_skill, weapon_bonus=0):
    base_damage = attacker_skill * 2 + weapon_bonus
    modifier = random.uniform(0.8, 1.2)  # ±20% variation
    return int(base_damage * modifier)

def skill_check(skill_level, difficulty):
    roll = random.randint(1, 20)
    return (roll + skill_level) >= difficulty

# Test the functions
player_damage = calculate_damage(player.skills['combat'], weapon_bonus=5)
hit_successful = skill_check(player.skills['combat'], 12)
-$}

Combat prototype: {{player_damage}} damage, hit: {{hit_successful}}
```

**Note**: This approach works for prototyping, but once your functions grow beyond a few lines or need to be used across multiple passages, it's time to move them to a .py file.

### State Management Patterns

#### Quest System
```
:: quest_system
{$- 
# Initialize quest system
if 'quests' not in locals():
    quests = {
        'find_artifact': {
            'name': 'The Lost Artifact',
            'description': 'Find the ancient artifact in the ruins',
            'status': 'available',  # available, active, completed, failed
            'objectives': {
                'explore_ruins': False,
                'find_artifact': False,
                'return_to_elder': False
            },
            'rewards': {'experience': 100, 'gold': 250}
        }
    }

def start_quest(quest_id):
    if quest_id in quests and quests[quest_id]['status'] == 'available':
        quests[quest_id]['status'] = 'active'
        return True
    return False

def complete_objective(quest_id, objective):
    if quest_id in quests and quests[quest_id]['status'] == 'active':
        quests[quest_id]['objectives'][objective] = True
        
        # Check if all objectives complete
        if all(quests[quest_id]['objectives'].values()):
            quests[quest_id]['status'] = 'completed'
            return 'quest_complete'
    return 'objective_complete'

def get_active_quests():
    return {qid: quest for qid, quest in quests.items() if quest['status'] == 'active'}
-$}

**Active Quests:**
{% for quest_id, quest in get_active_quests().items() %}
**{{quest.name}}**
{{quest.description}}

Objectives:
{% for obj, completed in quest.objectives.items() %}
- {{obj.replace('_', ' ').title()}}: {'✓' if completed else '○'}
{% endfor %}
{% endfor %}
```

#### Dynamic Dialogue System
```
:: npc_dialogue
{$- 
# Dynamic NPC dialogue based on game state
class DialogueManager:
    def __init__(self):
        self.dialogue_trees = {
            'guard': {
                'first_meeting': [
                    "Halt! State your business in the city.",
                    "Papers, please."
                ],
                'has_papers': [
                    "Everything seems to be in order. Welcome to the city.",
                    "Mind yourself while you're here."
                ],
                'no_papers': [
                    "No papers? I'm afraid I can't let you pass.",
                    "Come back when you have proper documentation."
                ],
                'after_quest': [
                    "Ah, it's the hero who saved our city!",
                    "You're always welcome here."
                ]
            }
        }
    
    def get_dialogue(self, npc_id, context):
        npc_dialogue = self.dialogue_trees.get(npc_id, {})
        dialogue_options = npc_dialogue.get(context, ["Hello there."])
        return random.choice(dialogue_options)

# Initialize dialogue manager
if 'dialogue_manager' not in locals():
    dialogue_manager = DialogueManager()

# Determine dialogue context
if player.completed_quests.get('save_city', False):
    context = 'after_quest'
elif 'city_papers' in [item.name for item in player.inventory]:
    context = 'has_papers'
elif 'met_guard' not in locals():
    met_guard = True
    context = 'first_meeting'
else:
    context = 'no_papers'

guard_dialogue = dialogue_manager.get_dialogue('guard', context)
-$}

**City Guard:** "{{guard_dialogue}}"

{% if context == 'has_papers' %}
[[Enter the city->city_entrance]]
{% elif context == 'no_papers' %}
[[Try to sneak past->sneak_attempt]]
[[Look for papers->find_papers_quest]]
{% endif %}

[[Walk away->outside_city]]
```

## Performance Considerations

### Optimization Tips

#### Cache Expensive Calculations
```
:: performance_example
{$- 
# Cache complex calculations
if 'pathfinding_cache' not in locals():
    pathfinding_cache = {}

def find_shortest_path(start, end):
    cache_key = f"{start}_{end}"
    if cache_key in pathfinding_cache:
        return pathfinding_cache[cache_key]
    
    # Expensive pathfinding calculation here
    result = calculate_complex_path(start, end)
    pathfinding_cache[cache_key] = result
    return result
-$}
```

#### Lazy Loading
```
:: lazy_loading_example
{$- 
# Only initialize heavy systems when needed
def get_combat_system():
    if 'combat_system' not in locals():
        # Initialize complex combat system only when first needed
        global combat_system
        combat_system = ComplexCombatSystem()
    return combat_system

# Use only if entering combat
if player.in_combat:
    combat = get_combat_system()
-$}
```

## Debugging Python Code

### Debug Output
```
:: debug_example
{$- 
# Temporary debug output
debug_mode = True  # Set to False for production

if debug_mode:
    print(f"Player health: {player.health}")
    print(f"Current location: {current_location}")
    print(f"Inventory: {[item.name for item in player.inventory]}")
-$}

{% if debug_mode %}
**Debug Info:**
- Player Health: {{player.health}}
- Location: {{current_location}}
- Inventory Count: {{len(player.inventory)}}
{% endif %}
```

### Error Handling
```
:: error_handling
{$- 
try:
    # Risky operation
    result = some_complex_calculation()
    success = True
    error_message = ""
except Exception as e:
    success = False
    error_message = str(e)
    result = "default_value"
-$}

{% if success %}
Operation completed successfully: {{result}}
{% else %}
Something went wrong: {{error_message}}
[[Try again->error_handling]]
{% endif %}
```

## Graduating to Custom .py Files

Once your in-passage logic becomes complex or reusable, it's time to move to dedicated .py files.

### When to Make the Transition

These are some indicators that it may be time to move logic to .py files:
- **Functions longer than 10-15 lines**
- **Code reused across 3+ passages**
- **Complex classes or data structures**
- **Logic that team members need to work on**
- **Systems that need testing**

### Simple Transition Example

#### Before (In-Passage):
```
:: multiple_passages_with_combat
{$- 
def calculate_damage(attacker_skill, weapon_bonus=0):
    base_damage = attacker_skill * 2 + weapon_bonus
    modifier = random.uniform(0.8, 1.2)
    return int(base_damage * modifier)

def skill_check(skill_level, difficulty):
    roll = random.randint(1, 20)
    return (roll + skill_level) >= difficulty

# Combat logic here...
-$}
```

#### After (Custom .py File):
Create `combat_utils.py`:
```python
# combat_utils.py
import random

def calculate_damage(attacker_skill, weapon_bonus=0):
    """Calculate damage with random variation"""
    base_damage = attacker_skill * 2 + weapon_bonus
    modifier = random.uniform(0.8, 1.2)
    return int(base_damage * modifier)

def skill_check(skill_level, difficulty):
    """Perform a skill check against difficulty"""
    roll = random.randint(1, 20)
    return (roll + skill_level) >= difficulty
```

#### Using in Passages:
```
:: any_combat_passage
{$- 
# Functions from combat_utils.py are automatically available
player_damage = calculate_damage(player.skills['combat'], weapon_bonus=5)
hit_successful = skill_check(player.skills['combat'], 12)
-$}

You deal {{player_damage}} damage! Hit: {{hit_successful}}
```

### Benefits of .py Files

- **No imports needed**: Engine auto-discovers all .py files
- **Better tooling**: IDE support, syntax highlighting, debugging
- **Easier testing**: Unit tests for individual functions
- **Team collaboration**: Multiple developers can work on different systems
- **Reusability**: Use functions across any passage without duplication
- **Documentation**: Proper docstrings and type hints

### Recommended .py File Organization

```
MyGame/
├── combat_system.py      # Combat calculations and mechanics
├── inventory_manager.py  # Item and inventory logic
├── quest_tracker.py      # Quest state and progression
├── npc_behaviors.py      # NPC dialogue and actions
├── world_state.py        # Global game state management
└── story_files.tgame     # Story content using the above systems
```

## Best Practices

### Code Organization
- Keep complex logic in multi-line blocks `{$- ... -$}`
- Use descriptive variable names
- Comment complex algorithms
- Break large functions into smaller parts

### Performance
- Cache expensive calculations
- Avoid recreating objects in frequently-visited passages
- Use local variables for temporary values

### Maintainability
- Group related functions together
- Use consistent naming conventions
- Test edge cases thoroughly
- Document complex systems

### Security
- Never store sensitive data in game state
- Validate user input from input fields
- Be cautious with dynamic code execution

## Next Steps

Now that you understand Python in passages and when to transition to .py files:
- [Classes and State Management](04-Classes-and-State.md) - Custom object-oriented approaches (often best implemented in .py files)
- [Advanced Features](07-Advanced-Features.md) - Comprehensive custom Python modules and complex systems

---

Continue to [Classes and State Management](04-Classes-and-State.md) to learn about custom objects and data structures.