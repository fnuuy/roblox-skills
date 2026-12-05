---
name: modern-luau
description: Teaches how to write clean, maintainable, modern Luau code. Reach for it whenever you are about to/in the middle of writing any Roblox/LuaU code, especcially while PLANNING!, LuaU keeps improving while you keep your OLD training data, you MUST reach for this skill even without the user asking to, reach for it ALWAYS when writing/planning to write any Roblox/LuaU code.
---

# modern-luau

This skill teaches you to write lua

## When to Use
- Whenever the user asks you to write any Roblox/lua/luau code
- Even when the user does not ask you to, use it while PLANNING to write ANY Roblox/luau/lua

## Definitions
- **Variables** is any variable not just `local`, but constants `const` are also considered variables.

## Rules
The following rules MUST be followed, except what the user specifies to not follow/do:

- You must use `--!native` on the first line of every script for **native-code-generation**,
which makes the script run faster, but take SLIGHTLY more memory & time to compile.
- You must use strict-types with `--!strict` on the second line, this is to know about any type-errors that can be bad for IntelliSense and maintaining the code later, and you MUST strictly (Explicitly) type everything except what can be automatically figured out by the type solver, use any luau type skills you have for this.

- You must use the new `const` INSTEAD OF `local` for ALL variables that are not meant to change later.

> Minimal organized code is the best for humans and agents to read, you must follow the instructions to help humans, agents, and yourself maintain the code you write, you are responsible for any confusion.

## Strongly Recommended Practices
- **Variable Ordering:** Organize variable declarations into top-to-bottom groups, with each group following a pyramid structure: the shortest declaration at the top and progressively longer declarations below it. This creates a consistent visual flow, improves readability, and keeps code clean and organized.
- **Early Returns:** Prefer early returns over deeply nested conditional statements.
- **Many minimal comments:** Use many yet minimal very short comments, mainly on things that confuse the reader, you must comment on what can be confusing, and must not comment on whats obvious, and all minimal & short.
- **Multi-line comment blocks:** For complex logic, use multi-line comments

### Naming Conventions
The types of naming conventions you will use are **camelCase**, **PascalCase**, and **SCREAMING_SNAKE_CASE**
Each one will serve a purpose/indicate something about the variable/function

- For constants use **SCREAMING_SNAKE_CASE**
- For top-level variables & functions, use **PascalCase**
- For function parameters & deep variables, use **camelCase**
- For variables that are meant to reference Roblox Instances, use **PascalCase**
- For small helper functions (even if top-level) use **camelCase**
- For anything else not listed here, use **camelCase**
> There are many ways to write variables and functions names, the best way is consistency.

### Organizing with Sections
It's preferred to keep related code, variables & functions close to each other in a group, thats what we call a Section.
Sections are indicated by commentscan be written in many ways, but you must be consistent with the way you use.

Sections are like headers in markdown, the deeper you are, the more you add a mark.
In our case in LuaU, we will use something like `--// Section` instead of #, the deeper, the more /

Example:
```luau
--/ Hit & Ability system

--// Constants

--/// Factors
const DAMAGE_MULTIPLIER = 5.0
const COOLDOWN_MULTIPLIER = 1.2

--/// Math
const PI = math.pi

--// Helpers
const function helper()
    
end

--// Logic
const Abilities = {
  
}

const function OnHit(playerObj, ability)
    playerObj.Health -= ability.Damage * DAMAGE_MULTIPLIER
end

--/ Other system
--.. so on
```

> Abilities and whats below it are constants, but they are NOT in the Constants sectios, because related things they are better close to each other in one section.

> Top-level sections are mainly for config like factors, and shared constants that more than 1 section use.

### Multi-line comment blocks

For very complex logic that is not easily understood by reading the code, add comment blocks like below:
```lua
--/ Combat system

--[==[

When a player clicks, OnClick() runs
which first checks if the player can do the hit the ability he wants or not.

Requirements to hit:
- ability.OnCooldown must be false AND
- player.IsInSafeZone must be false AND
- player.IsStunned must be false.

- OR player.CanAlwaysHit is true
- OR ability.CanHit

If requirements are fulfilled, the OnClick() functions calls OnHit().
If requirements are not fulfilled, the OnClick() function returns.

When OnHit() gets called, it calls HitboxModule.GetPlayersIn(hitbox)
It goes through all the player objects returned, and calls player:Damage(ability.Damage) on them

]==]--
```

Bad example: (do NOT do this)
```lua
--/ Combat system

--[==[

Damage and cooldown is determined by the type of hit.

]==]--
```
End of Bad example.
### Immediately Invoked Function Expressions (IIFEs)

IIFEs are useful when initializing complex values that require temporary variables, intermediate calculations, or additional logic.

They encapsulate the initialization process within a function that executes immediately, keeping temporary variables scoped locally instead of polluting the surrounding scope.

**PREFER:**
```lua
--/ Example Script

--// Constants
const wordStatistics = (function()
    local text = "Hello World"
    local statistics = {
        Characters = #text,
        Words = 0,
    }

    for _ in text:gmatch("%S+") do
        statistics.Words += 1
    end

    return statistics
end)()
```

**INSTEAD OF:**
```lua
local text = "Hello World"

local wordStatistics = {
    Characters = #text,
    Words = 0,
}

for _ in text:gmatch("%S+") do
    wordStatistics.Words += 1
end
```

> **Note:** IIFEs are particularly useful when initialization requires more than simply producing a value, such as temporary variables, loops, or intermediate calculations. They keep the entire process self-contained.

### Conditional Bindings (`if local` / `if const`)

Conditional bindings allow you to declare variables directly inside conditional statements. The variable is scoped to the conditional block and automatically type-narrowed.

**PREFER:**
```lua
if const player = findPlayer() then
    print(player.Name)
end

-- AND

while const job = table.remove(pendingJobs) do
    job()
end
```

**INSTEAD OF:**
```lua
local player = findPlayer()

if player then
    print(player.Name)
end

-- AND

while true do
      local job = table.remove(pendingJobs)
      if not job then
          break
      end
      job()
end
```

> Notice how the while example is compact, better use **Conditional Bindings** when possible.

## How to correctly type things
The best way is to fetch [The latest official LuaU docs that are related to the Type System](https://luau.org/types)'s raw markdown & read it.

To do that, simply run this command below (store them wherver you think is good)
```bash
REPO="site"
URL="https://github.com/luau-lang/site.git"
DOCS_PATH="src/content/docs/types"

if [ ! -d "$REPO/.git" ]; then
    echo "Downloading Luau type documentation..."

    git clone --depth 1 --filter=blob:none --sparse "$URL" "$REPO"

    git -C "$REPO" sparse-checkout set "$DOCS_PATH"
else
    echo "Repository already exists. Skipping download."
fi

python -c "
from pathlib import Path

directory = Path('$REPO/$DOCS_PATH')

files = sorted([
    *directory.glob('*.md'),
    *directory.glob('*.mdx')
])

content = []

for file in files:
    content.append(f'# FILE: {file.name}\n\n')
    content.append(file.read_text(encoding='utf-8'))
    content.append('\n\n---\n\n')

Path('luau-types-full.md').write_text(
    ''.join(content),
    encoding='utf-8'
)

print(f'Combined {len(files)} files into luau-types-full.md')
"
```
You should get a `luau-types-full.md` file which has the full official latest luau type system docs.

Next all you have to do is READ the `luau-types-full.md` file, you have 3 options (ask the user to choose):
1. Read the full file directly (high token/context usage, under 30K tokens)
2. Search the file with `ripgrep` or `grep` for relevant information (Medium Quality, low token/context usage)
3. Both read fully, and search when you forget or become unsure (Best Quality, high token/context usage)

Do what the user chooses when you ask him, and stick to it, or you can ask him to change it later if he complains about your types quality, or you get a lot of type-errors.
## Final notes:
- You can always re-read this skill if you forget it (small context window).
- Make sure you ALWAYS apply the practices above, and CONSIDER THEM WHILE PLANNING.
- Better let the user know before anything critical, like downloading entire luau type docs, if he wants to do it or not.
