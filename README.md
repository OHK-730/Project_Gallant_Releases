# Project Gallant

**[Download Playtest 06 for Windows](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest/download/Gallant-Playtest-Win64.zip)** · [Release notes](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest)

A co-op horde shooter for one to four players on Windows x64. Cross the Shield Line with your squad of armored knights and shut down the walking drone printers before you run out of lives. Orange infantry fight alongside you. Blue infantry and flying Geists are hostile.

The battlefield includes lightning and rapid flashes during combat.

## Start a match

1. Have everyone extract the **entire ZIP** into a fresh folder and open **Play Direct.bat**. Choose **Solo** to play offline.
2. For co-op, one player picks **Host** and a force size. Leave the map seed blank for a new battlefield or enter a seed to revisit one. Use **Copy LAN IP** for players on the same router and **Copy public IP** for everyone else. Share the address privately and click **Host battlefield**.
3. Once the host is in the game, friends choose **Join**, paste the address without a port and click **Join squad**. Direct and Radmin remember separate host addresses on this PC. Each player can choose the rapid-fire Vesper or the explosive Bastion in the launcher.
4. Check the **KNIGHTS** count. The host counts toward the four-player limit and presses **Enter** to begin.

Direct hosting temporarily opens UDP 7777 on the router. It requires a public IPv4 address, a router with NAT-PMP and a Windows Firewall rule allowing Gallant on UDP 7777. Players joining need no router setup. If hosting is unavailable, try a different host or use **Play Battlefield.bat** on all PCs with the same Radmin VPN network and share the host's Radmin address.

Keep the host running throughout the session. After victory or defeat, the host can press **Enter** to replay the map. To change force size mid-match, press **B**, use Left or Right, then press **Enter** to restart for everyone on the same terrain. **B** cancels. Relaunch for a new map.

## Report a slowdown

Check FPS and frame time under the objective. Press **Esc** after a slowdown and select **Save performance report and show in folder**. Send the highlighted CSV privately to the host and mention what was happening. **F6** saves a report to `Gallant/Saved/Performance` without leaving the action.

Each report covers up to about 90 seconds of play. It includes CPU and GPU models, frame timings, resolution, ping, map seed and battle counts. It excludes names and IP addresses. Nothing uploads automatically.

## Exsomanate Geistholms

Destroy **all three or four Geistholms in 15 minutes**. Your squad shares eight lives. The stone formations mark north and the tiered city marks south. Press **M** to find active printers marked by amber rings. Your marker is white and squadmates are green.

- Shoot a blue hinge light to break a dome plate. Hold **G** and look for the green double ring inside the exposed bowl. Release to throw. A grenade exploding inside the bowl destroys the printer.
- You can also break legs and use the winch to pull the walker over, exposing its focus. Shooting off the grasper stops production, but you still have to destroy the printer.
- Geists dive in groups of at least 30. Sidestep after they commit or hold **Left Ctrl** to break them on impact. Wrecks collect on the side they came from. Surviving drones can keep attacking after their printer falls.

Start with **Line**. **Legion** brings a larger first wave. **Overload** is a stress test with up to 105 allies, 225 enemy infantry, four Geistholms and a ceiling of 12,000 Geists as production ramps up. Expect frame drops at high counts.

## Controls

| Input | Action |
| --- | --- |
| WASD and mouse | Move and aim |
| Shift | Stride |
| Hold Left Ctrl | Brace or brake during a forward run. Allow more stopping distance downhill. |
| Left mouse | Fire |
| Hold right mouse | Aim over your shoulder |
| R | Reload. Empty magazines reload automatically. |
| Hold G, release to throw | Preview a grenade's path and bounce. Four grenades per life. |
| Space | Mantle a ledge |
| Middle mouse | Shove |
| Hold Q | Reel in a target |
| F | Charge |
| E | Deploy a ward |
| M | Tactical map |
| H | Controls |
| B | Host battle settings |
| Esc | Free the mouse and open the menu. Solo pauses. Co-op keeps running. |

Your orange backpack gauge shows health. You no longer heal between fights. Protect the rear turbine. Release Brace and the winch and finish any reload or grenade throw before climbing.

See **Field Guide.txt** in the ZIP for troubleshooting. When reporting a problem, include the map seed, force size, number of knights and whether you hosted or joined. GitHub's automatic source archives contain only this guide.
