# Radiant Language & Game Engine

![Radiant Logo Light](https://dummyimage.com/600x200/000/fff&text=Radiant+Logo+Light)
![Radiant Logo Dark](https://dummyimage.com/600x200/111/fff&text=Radiant+Logo+Dark)
![Radiant Symbol](https://dummyimage.com/200x200/222/fff&text=R)

---

## About

Radiant is a **scripting language and game engine** built for games.  
It is designed to be simple, fast, and readable.  

- `{}` is used for **classes and entities**.  
- `[]` is used for **assets, models, and resources**.  
- Keywords are minimal and human-readable.  

**Example**
```radiant
if {player}.health less 1
    kill {player}
end
````

---

## How It Works

1. Radiant scripts are saved with `.radiant` extension.
2. The Radiant parser reads the script.
3. Each command maps to an engine function (move, attack, UI, etc.).
4. The engine executes these commands in real time.
5. Developers extend Radiant by adding libraries and APIs.

---

## Syntax Reference

### Structure

* `define` – create a variable or class
* `set` – assign a value
* `get` – retrieve a value
* `function` – define a function
* `return` – exit function with a value
* `end` – close a block
* `import` – include external module
* `export` – expose a module or function
* `package` – group functions together
* `alias` – shorthand for names

### Flow Control

* `if`, `else`, `elseif`, `endif`
* `while`, `endwhile`
* `for`, `endfor`
* `break`, `continue`

### Logic & Operators

* `and`, `or`, `not`
* `equals`, `greater`, `less`
* `in`, `is`, `as`, `match`

### Data

* `list`, `map`
* `add`, `remove`
* `length`, `contains`
* `sort`, `reverse`
* `first`, `last`

### Events

* `event`, `on`, `emit`
* `async`, `await`
* `try`, `catch`, `finally`, `throw`

### Player & Entity

* `is_alive({player})`
* `set_health({player}, value)`
* `get_health({player})`
* `add_health({player}, value)`
* `set_mana({player}, value)`
* `get_mana({player})`
* `set_position({player}, {x}, {y}, {z})`
* `get_position({player})`
* `teleport({player}, {location})`
* `kill({player})`
* `add_item({player}, {item})`
* `remove_item({player}, {item})`
* `has_item({player}, {item})`
* `get_inventory({player})`
* `equip_item({player}, {item})`
* `deal_damage({player}, value)`
* `give_damage({attacker}, {target}, value)`
* `heal({player}, value)`
* `set_armor({player}, value)`
* `get_armor({player})`

### World

* `spawn({object}, {location})`
* `despawn({object})`
* `set_weather({weather_type})`
* `get_weather()`
* `set_time({time})`
* `get_time()`

### Movement

* `move_to({entity}, {x}, {y}, {z})`
* `jump({entity})`
* `set_speed({entity}, value)`
* `get_speed({entity})`

### UI

* `ui_show {player}, [text]`
* `ui_hide {player}, [element]`
* `ui_button {player}, [label], function`
* `ui_bar {player}, [name], value`
* `ui_update {player}, [element], value`
* `ui_clear {player}`

### Effects

* `effect_spawn [effect], {location}`
* `effect_stop [effect], {entity}`
* `effect_attach [effect], {entity}`
* `effect_area [effect], {location}, radius`
* `effect_despawn [effect]`

### Sound

* `sound_play [sound], {location}`
* `sound_play_local [sound], {player}`
* `sound_stop [sound], {entity}`
* `sound_volume {player}, value`
* `sound_loop [sound], {entity}`

### Networking

* `send_message {player}, [text]`
* `broadcast [text]`
* `sync {entity}`
* `rpc {player}, function`
* `rpc_all function`
* `latency {player}`

### Anti-Cheat

* `check_speed {player}, max_value`
* `check_teleport {player}`
* `check_input {player}`
* `kick {player}, [reason]`
* `ban {player}, [reason]`
* `log_cheat {player}, [violation]`

### System / Debug

* `log [text]`
* `trace {entity}`
* `profile_start [tag]`
* `profile_end [tag]`
* `error [text]`
* `warn [text]`

### File / Save

* `save_data {player}, [key], value`
* `load_data {player}, [key]`
* `delete_data {player}, [key]`
* `save_world [name]`
* `load_world [name]`

### Security

* `hash [input]`
* `encrypt [data], [key]`
* `decrypt [data], [key]`
* `check_integrity [file]`

---

## Purpose

Radiant is not a general-purpose programming language.
Its focus is **games only**. The purpose:

* Make scripting **simple and readable**.
* Provide built-in support for **UI, effects, sound, networking, and anti-cheat**.
* Allow developers to extend their games with minimal boilerplate.

---

## License

Radiant is released under the **MIT License**.
You are free to use, modify, and distribute with attribution.

---

## Credits

Created by **Quantum**.
This is my own language and game engine project.
