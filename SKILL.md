---
name: vfx-designer
description: An introduction to the Roblox Studio "VFX Designer" plugin, how it works, and how you can use it, load it everytime you work with anything related to the VFX Designer plugin, including its module and add-ons.
---

# VFX Designer
The VFX Designer plugins a Roblox Studio plugin used to make advanced VFX without scripting, which is very extensible with add-ons.

## Defenitions
**Emit:** Emitting in the Roblox VFX design context basically means playing the VFX, instead of "Play the VFX" we say "Emit the VFX"
**Custom Tool:** Any useful tool that is not Roblox Studio's or the plugin's, tools are only in edit-mode, not in-game, plugin's tools are CurveEditor, GradientEditor, etc, while custom tools can be like an Animator, a Texture Generator, a Texture Upscaling tool, etc.
**Custom Effect:** Any effect that is not native to Roblox or the plugin and made with an add-on to be played in edit mode AND in-game, native effects examples are ParticleEmitter, Beam, Trail, etc, A Custom Effect is like a Crater, Debris, LightningBeams etc
**Enable/Disable:** Enabling an effect means to keep it actively playing until disabled, so an emitted effect plays and ends on its own, an enabled one keeps playing until disabled

## References
| Name | Description | When to read |
| ---- | ----------- | ------------ |
| modern-luau | Teaches you how to write good luau code | Whenever you to write any Roblox/LuaU code (ESPECIALLY WHILE PLANNING) |

## Plugin Deep-dive
Deep dive in the plugin and how you can use it.

### Attributes
Attributes in Roblox are custom properties we can add freely to Instances, which is what we use to store properties of our custom effects.

The main attributes of VFX are:
- EmitCount: How much to emit at once when the VFX is played (mainly for ParticleEmitters)
- EmitDuration: How long an effect is enabled for
- EmitDelay: How long to wait before playing an effect
- EmitRepeat: How many times to play the effect (default = 1) 
- EmitInterval: How long to wait before each repeatition (default = 0.1)
- EmitClone: Whether to clone the effect and emit the clone instead of the main effect
- EmitRandom: How many things to pick from a container (that contains multiple effects) to emit

There are many more attributes, but they belong to add-ons.

### Asset Library
The Asset Library is a huge collection of open-source public assets + local assets that users can add themselves.
Where also anyone can publish assets for everyone to use at any time (agents cannot publish assets yet, but they can use library)

There are many asset types, which include:

0. Folders/Filters
1. Images/Flipbooks
2. Multi-frame Flipbooks (multiple image ids)
3. Sounds
4. Models
5. Add-ons
6. Animations
7. Themes

The user can interact with the library though a browser-like window UI in the plugin, where he can create tabs, search, make folders, upload assets, & more.
Agents can only interact with it through the API that it provides, which is accessed with `shared.fx.library` in Edit Mode only, not available during Playtest.

### Add-ons

Add-ons are a way for anyone to make custom effects & add custom features to the plugin, using it's UI Library, util, and other tools it provides.
Add-ons can be used to make custom effects that play in-game and studio, and custom tools that make it easier to make VFX, such as a custom texture lab, an animator, and more.

When the user/agent makes an add-on, they first start with the addon_template, which is a template for adding custom effects (not custom tools) since they are what add-ons are mainly made for.

Add-ons work this way:
Every add-on has 2 main modules, one is optional, and the other is required

addon (ModuleScript, a module that only runs in plugin enviroment, never in-game, can have any name)
-- game (ModuleScript, must be named exactly 'game' to be recognized and cloned under plugin's game module)

ReplicatedStorage
- vfx (ModuleScript, VFX Designer's module to play effects in-game)
-- modules (Folder, Dependencies, which are mainly installed add-ons)
--- CoolCustomEffect (ModuleScript, an addon named CoolCustomEffect that you have installed, it's 'game' module gets cloned here to be installed by the main 'vfx' module)

Once you create an add-on, the best way is to start is to read and understand both modules, you have 2 ways:
1. If you want to make a Custom Tool, delete the 'game' module, read the plugin's docs at https://vfx.design/docs to learn how to use the API.
2. If you want to make a Custom Effect (most common) then simply read the template that spawns in when you create an add-on, and understand it, then you can simply add your own properties and code to make the effect happen.

Remember that anything that should run in-game must go in the 'game' module, but that doesn't can't add custom UI and modules under it, you can, you can add any instance you want under either module, but only the 'game' module will be used in-game.

Also keep in mind that there are different behaviours between Edit Mode and Playtest/game mode.
For example, physics does not work in Edit Mode, but the plugin makes it work on parts that have the tag "PhysicsVFX".
You should read more about what the module and plugin does so you don't miss things like this, read at https://vfx.design/docs/create-addons

The studio-only API reference is available at https://vfx.design/docs/studio-api, the module's docs are at https://vfx.design/docs/module
