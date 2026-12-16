<div align="center">

# ⌨️ KeyPressed

![Lua 5.1](https://img.shields.io/badge/Lua_5.1-00007C?style=for-the-badge&logo=lua&logoColor=white) ![WoW Retail 12.x](https://img.shields.io/badge/WoW_Retail_12.x-1E90FF?style=for-the-badge&logo=battledotnet&logoColor=white) [![CurseForge](https://img.shields.io/badge/CurseForge-F16436?style=for-the-badge&logo=curseforge&logoColor=white)](https://www.curseforge.com/wow/addons/keypressed)

[![test](https://github.com/Fontihate/KeyPressed/actions/workflows/test.yml/badge.svg)](https://github.com/Fontihate/KeyPressed/actions/workflows/test.yml)

</div>

A lightweight **World of Warcraft** addon that makes your action buttons glow while you hold their keybind, so you always see what you are pressing.

## ✨ Features

- **Instant feedback:** the button glows while the key is down and fades out when you release it.
- **Seven glow styles**, with your own color, opacity, size and an optional pulse.
- **Every default bar:** main bar, the extra bars, stance and pet bars.
- **No dependencies**, a single Lua file.

## 📦 Install

From **[CurseForge](https://www.curseforge.com/wow/addons/keypressed)**, or by hand:

1. Download this repository.
2. Put the `KeyPressed` folder in `World of Warcraft/_retail_/Interface/AddOns/`.
3. Restart the game, or type `/reload`.

## 🎮 Use

Type `/kp` to open the settings. Changes apply at once and are saved for your account.

| Setting | What it does |
|---|---|
| Pulse / Fade out | Animations while holding and on release |
| Intensity / Size | How bright and how large the glow is |
| Style | One of seven textures |
| Color | Red, green, blue and alpha |

## 🧠 How it works

The addon hooks `SetButtonState` on the default action buttons with `hooksecurefunc`. It only listens: it never replaces Blizzard's code or touches what a button does.

## 📄 License

[MIT](LICENSE) · By [Fontihate](https://github.com/Fontihate)
