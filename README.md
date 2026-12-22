# Project Gallant

A co-op horde shooter for one to four players on Windows. Pilot an armored knight and fight alongside orange Slinks and Trudgers against blue infantry and swarms of Geists. Each battlefield has a map seed that determines its hills, roads and cover.

**[Download the Windows playtest](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest/download/Gallant-Playtest-Win64.zip)** · [Release notes](https://github.com/OHK-730/Project_Gallant_Releases/releases/latest)

## Start a match

1. Extract the entire **Gallant-Playtest-Win64.zip** into a fresh folder. Open **Play Battlefield.bat**. Choose **Solo** to play offline. No Unreal Editor installation is required.
2. For co-op, have everyone download the same build and connect to the same Radmin VPN network.
3. One player chooses **Host** and a scenario. Share the displayed Radmin IPv4 address privately with the other players. The host counts as one of the four knights.
4. The others choose **Join** and enter the host's address. Once the knight count is correct, the host presses **Enter**.

The host uses UDP 7777 on the Radmin adapter. Keep the host running throughout the session. After a win or loss, press **Enter** to replay the map. Relaunch to change scenarios or generate new terrain.

## Choose a scenario

| Scenario | Goal | Time | Shared lives |
| --- | --- | --- | --- |
| Skirmish | Clear a blue infantry patrol | 2:30 | 4 |
| All-out War | Defeat four infantry waves under drone attack | 6:00 | 8 |
| Objective | Secure relays A and B in order | 4:00 | 8 |

For Objective, stay inside the amber lights for ten seconds at each relay. Enemy infantry inside the circle pause the capture.

## Controls

| Input | Action |
| --- | --- |
| WASD and mouse | Move and aim |
| Shift | Stride |
| Left and right mouse | Rifle and shotgun |
| Space | Shove |
| Hold Q | Reel in a target |
| F | Charge |
| E | Deploy a ward |
| M | Tactical map |
| H | Controls |

**Orange** units are friendly. **Blue** units are hostile. The white marker shows your position and facing. Green markers show the other knights.

See **Field Guide.txt** inside the Windows ZIP for troubleshooting. GitHub’s automatic source archives contain only this guide.
