# 🎮 FiveM Idle Camera Deactivator

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![FiveM](https://img.shields.io/badge/FiveM-Ready-green.svg)](https://fivem.net/)
[![Version](https://img.shields.io/badge/version-1.0.0-brightgreen.svg)](fxmanifest.lua)

> A lightweight FiveM resource that keeps you in control by preventing the annoying automatic idle camera from taking over! 🎥✨

## 💡 What Does This Do?

Ever gotten up to grab a snack or respond to a message, only to come back and find your camera doing its own cinematic tour? Yeah, we've all been there! 😅

This tiny but mighty resource **automatically disables the idle camera** (also known as cinema mode) in GTA V, so your camera stays exactly where you left it—no matter how long you're AFK.

## ✨ Features

- 🚫 **No More Idle Camera** - Keeps that pesky automatic camera away
- 🚗 **Works Everywhere** - Prevents idle cam both on foot and in vehicles
- ⚡ **Super Lightweight** - Minimal performance impact (checks only once per second)
- 🔧 **Plug & Play** - Just drop it in and forget about it!
- 💯 **Zero Configuration** - Works out of the box

## 📦 Installation

Installing is as easy as 1-2-3! 

1. **Download** this resource
2. **Drop** the folder into your `resources` directory
3. **Add** this line to your `server.cfg`:
   ```
   ensure fivem_lero_deactivate_idle_cam
   ```
4. **Restart** your server and enjoy! 🎉

## 🛠️ How It Works

The script runs a simple loop that continuously invalidates the idle camera functions, preventing them from activating. It's optimized to check only once per second (since the idle camera normally takes 30 seconds to activate), keeping your server performance smooth! 

## 💻 Technical Details

- **Framework**: Standalone (no dependencies!)
- **Side**: Client-side only
- **Performance**: ~0.00ms (negligible impact)
- **Compatibility**: Works with all FiveM servers

## 🤝 Contributing

Found a bug? Have an idea? Feel free to open an issue or submit a pull request! All contributions are welcome and appreciated! 💖

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created with ❤️ by **LERO**

---

<div align="center">
  
If this resource helped you, consider giving it a ⭐ - it really helps with visibility!

**Happy gaming!** 🎮✨

</div>
