# Project Gallant

**[Download Playtest 07 for Windows x64](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest/download/Gallant-Playtest-Win64.zip)** · [Release notes](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest)

Lead one to four Knights across a war-torn front. Fight alongside the Armsmen, board moving factories and bring down the printers feeding the enemy line. Combat includes lightning and rapid flashes.

## Start a match

1. Everyone should extract the **entire Playtest 07 ZIP into a fresh folder**. Open **Play Direct.bat**, choose the automatic **Messer-K1** or explosive **Anchor-K7**, then pick Solo, Host or Join. **Play Campaign.bat** is an offline shortcut.
2. The host chooses a force size and clicks **Host campaign**. Start with **Line**. Overload is a stress test and can cause frame drops.
3. Share the host's address privately. Use **Copy LAN IP** for friends on the same router and **Copy public IP** for remote players. Once the host is in game, guests enter the address without a port and click **Join squad**. Direct and Radmin remember separate join addresses.
4. On the campaign map the host selects an available site with the arrow keys or mouse. **F** cycles the force size, **W** switches the host's weapon and **Enter** deploys everyone together. Guests can also join a battle in progress.
5. The host can recall the squad with **Backspace** or press **Enter** after victory or defeat to return to the map. Progress saves locally on the host's PC. **G** on the board shows a simulated global map.

Direct hosting requests a temporary UDP 7777 mapping. It needs a public IPv4 address, NAT-PMP support on the router and a Windows Firewall rule allowing the game on UDP 7777. Joining requires no router setup. If direct hosting is unavailable, try another host or have everyone open **Play Battlefield.bat** on the same Radmin VPN network and use the host's Radmin address.

## Destroy enemy printers

Destroy **three or four printers in 15 minutes**. Your squad shares eight lives. Press **M** to find printers marked with amber rings. Your marker is white, squadmates are green and allied Armsmen are orange.

- **Geistholm** — Shoot a blue hinge light to open the dome. Hold **G**, aim for the green double ring inside the bowl and release. A grenade detonating inside destroys the printer and brings down its airborne Geists. You can also break legs and use the winch to topple it.
- **Slinkholm** — Shoot both bars on the same side, hold **Q** to peel off the plate and destroy the exposed focus. Or board via the ramp and destroy both wall generators. At the press, use **X** to plant a charge and **X** again inside that bay to detonate. The train counts **once**, when all three cars are destroyed, even if they split up. Try **Play Slinkfab.bat** to practice.
- **Geist swarms** — Face an incoming dive and hold **Left Ctrl** to brace. A flank hit can still sweep you away. The optional team bonus calls for 1,500 Geists per Knight.

## Controls

| Input | Action |
| --- | --- |
| WASD and mouse | Move and orbit the camera |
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
| X | Plant or detonate a charge inside a Slinkholm bay |
| Esc | Free the mouse and open the menu. Solo pauses. Co-op keeps running. |

Your orange backpack gauge shows health. You no longer heal between fights. Protect the rear turbine. Release Brace and the winch and finish any reload or grenade throw before climbing.

See **Field Guide.txt** in the ZIP for troubleshooting. When reporting a problem, include the front, force size, number of knights and whether you hosted or joined. Choose the named Windows ZIP under Assets. GitHub's automatic source archives contain only this guide.

## Report a slowdown

Check FPS and frame time under the objective. Press **Esc** after a slowdown and select **Save performance report and show in folder**. Send the highlighted CSV privately to the host and mention what was happening. **F6** saves a report to `Gallant/Saved/Performance` without leaving the action.

Each report covers up to about 90 seconds of play. It includes CPU and GPU models, frame timings, resolution, ping, map seed and battle counts. It excludes names and IP addresses. Nothing uploads automatically.
