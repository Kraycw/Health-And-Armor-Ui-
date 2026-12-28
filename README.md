# Health And Armor Ui 
### Features

- ✅ Discreet UI (bottom left)
- ✅ Health bar + heart icon
- ✅ Armor bar + shield icon
- ✅ Gray bar background
- ✅ Customizable colors (health / armor)
- ✅ If **no kevlar** (armor = 0): both the bar **and** the shield circle disappear
- ✅ If health drops to **0**: the health bar stays visible (empty)
- ✅ Automatic notification at **50%** (half) for health / armor
- Installation (copy and paste into your server)

### 1) Download / copy the folder
1. Download this GitHub repository (**Code** button > **Download ZIP**) or clone it.
2. Copy the `fivem_hud` folder into your FiveM server's `resources` folded. 

### Example:

```text
YourServer/
└── resources/
    └── fivem_hud/
        ├── fxmanifest.lua
        ├── config.lua
        ├── client/
        ├── server/
        └── html/
```
> ⚠️ Important: keep the folder name `fivem_hud` (or update the name in your `server.cfg`).  
> Do not rename the `client`, `server` and `html` subfolders.

### 2) Add the resource to `server.cfg`
Add this line to your `server.cfg`:

```cfg
ensure fivem_hud
```

### 3) Restart
- Restart your server, or
- Start the resource from the console: `ensure fivem_hud`

The UI will appear automatically in game.
