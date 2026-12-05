---
name: vfx-designer
description: An introduction to the Roblox Studio "VFX Designer" plugin, how it works, and how you can use it, load it everytime you work with anything related to the VFX Designer plugin, including its module and add-ons.
---

# VFX Designer
The VFX Designer plugins a Roblox Studio plugin used to make advanced VFX without scripting, which is very extensible with add-ons.

## Defenitions
**Emit:** Emitting in the Roblox VFX design context basically means playing the VFX, instead of "Play the VFX" we say "Emit the VFX"
**Enable/Disable:** Enabling an effect means to keep it actively playing until disabled, so an emitted effect plays and ends on its own, an enabled one keeps playing until disabled

## References
| Name | Description | When to read |
| ---- | ----------- | ------------ |
| modern-luau | Teaches you how to write good luau code | Whenever you to write any Roblox/LuaU code (ESPECIALLY WHILE PLANNING) |

## Plugin Deep-dive
Deep dive in the plugin and how you can use it.

## Attributes
Attributes in Roblox are custom properties on Instances, which is what we use to store properties of our custom effects.

The main attributes of VFX are:
- EmitCount: How much to emit at once when the VFX is played (mainly for ParticleEmitters)
- EmitDuration: How long an effect is enabled for
- EmitDelay: How long to wait before playing an effect

### Asset Library
The Asset Library is a huge collection of open-source public assets + local assets for each user, the user can publish assets for everyone to use at any time (agents cannot publish assets yet)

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

### Add-ons
