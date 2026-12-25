# Project Gallant

A co-op horde shooter for one to four players on Windows. Pilot an armored knight and fight alongside orange Slinks and Trudgers against blue infantry and swarms of Geists. Each battlefield is 192 m on each side. The host can enter a map seed to replay the same hills, roads and cover.

**[Download Playtest 05 for Windows](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest/download/Gallant-Playtest-Win64.zip)** · [Release notes](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest)

## Start a match

1. Extract the entire **Gallant-Playtest-Win64.zip** into a fresh folder. Open **Play Battlefield.bat**. Pick **Vesper** for rapid fire or **Bastion** for explosive shots. Choose **Solo** to play offline. No Unreal Editor installation is required.
2. For co-op, have everyone download the same build and connect to the same Radmin VPN network.
3. One player chooses **Host**, a scenario and a force size. Use **Copy IP** to share the Radmin IPv4 address privately with the squad. The host counts as one of the four knights.
4. The others choose **Join** and enter the host's address. Once the knight count is correct, the host presses **Enter**.

The host uses UDP 7777 on the Radmin adapter. Keep the host running throughout the session. After a win or loss, press **Enter** to replay the map. Press **B** to switch scenario or force size during play. Use Up and Down for scenario and Left and Right for force size. **Enter** restarts the battle for everyone on the same terrain. **B** cancels. Relaunch for a new map.

## Choose a scenario

| Scenario | Goal | Time | Shared lives |
| --- | --- | --- | --- |
| Skirmish | Clear a blue infantry patrol | 2:30 | 4 |
| All-out War | Defeat four infantry waves under drone attack | 6:00 | 8 |
| Objective | Secure relays A and B in order | 4:00 | 8 |

For Objective, stay inside the amber lights for ten seconds at each relay. Enemy infantry inside the circle pause the capture.

Geistholms launch the Geists in All-out War and Objective. Blue rings mark active printers. Disable them to stop new launches. Shoot off the grasper to stop scrap collection. Target the blue hinge lights to break a dome plate, then throw a grenade through the gap. A detonation inside the bowl destroys the printer.

Geists attack in groups of at least 30. Sidestep after they commit, or hold Left Ctrl to brace and break drones on impact. Larger flocks throw an unbraced knight farther.

## Choose a force size

Start with **Line** for a standard battle. **Legion** brings more infantry and faster drone production. **Overload** is a stress test. In All-out War it can field 105 allies, 225 enemy infantry and five Geistholms, with up to 12,000 Geists over time. Expect frame drops at high counts.

## Controls

| Input | Action |
| --- | --- |
| WASD and mouse | Move and aim |
| Shift | Stride |
| Hold Left Ctrl | Brace in place. During a forward run, brake quickly. Release Ctrl to stand. |
| Left mouse | Fire your primary |
| Hold right mouse | Aim over your shoulder |
| R | Reload. An empty magazine reloads automatically. |
| Hold G, release to throw | Preview a grenade’s flight and bounce. A green double ring marks a predicted explosion inside a printer bowl. Four grenades per life. |
| Space | Mantle a ledge |
| Middle mouse | Shove nearby enemies |
| Hold Q | Reel in a target |
| F | Charge |
| E | Deploy a ward |
| M | Tactical map |
| H | Controls |
| B | Host battle settings |

Your orange backpack gauge shows health. Protect the rear turbine. Face a ledge and release Brace and the winch before pressing Space. Finish reloading or throwing a grenade before climbing.

**Orange** units are friendly. **Blue** units are hostile. The white marker shows your position and facing. Green markers show the other knights.

See **Field Guide.txt** inside the Windows ZIP for troubleshooting. GitHub’s automatic source archives contain only this guide.
