# Plantopia

A real-time strategy game for Android in the style of Galcon, made in Unity. Your vegetables hold a few buildings on a map; the red and violet armies hold others. Send your soldiers from building to building to capture the whole map before the enemy does.

<p align="center">
  <img src="Assets/Graphics/vyvoj/11911153_10207793513895303_791493338_n.jpg" width="24%" alt="Pencil sketch of a broccoli soldier" />
  <img src="Assets/Graphics/vyvoj/12001865_10207919949616117_1421090470_o.jpg" width="40%" alt="The broccoli soldier coloured in Photoshop" />
</p>
<p align="center"><em>From notebook sketch to sprite: the characters were drawn by hand first (<code>Assets/Graphics/vyvoj/</code>).</em></p>

## How it plays

- **Buildings** show how many soldiers they hold. A building belongs to you, to one of the enemies, or to nobody.
- **Farms produce soldiers** on their own: yours every 3 seconds, the red army's every 4.3 s, and the violet army's every 4.1 s.
- **Forts defend themselves** by firing bullets in all directions twice a second.
- **Attack** by touching one of your buildings and dragging to another. Half of the soldiers in the first building march along the roads to the target. Each arriving soldier removes one defender; when none are left, the building becomes yours. Sending soldiers to your own building reinforces it.
- **Two AI opponents** (red and violet) pick targets on their own and send their armies too.
- **Win** when no enemy building is left; **lose** when you have none.
- **Four levels**, unlocked one by one from the level selector.

## Project

| | |
| --- | --- |
| Engine | Unity 5.2.1f1 |
| Platform | Android (also playable with the mouse in the editor) |
| Language | C# |

```text
Assets/
├── Scenes/            MainMenuScene, LevelSelectorScene, Lvl1–Lvl4
├── Scripts/
│   ├── Game/          Buildings, player input, soldier sending, AI controllers,
│   │                  fort shooting, road paths, win/lose check, camera
│   ├── LevelSelector/ Level unlocking
│   └── MainMenu/      Menu panels
├── Prefabs/           Buildings, soldiers, enemy controllers, UI
├── Graphics/          Sprites, menu art, and concept sketches (vyvoj/)
└── Music/
```

| Script | What it does |
| --- | --- |
| `BuildingsScript.cs` | Owner, soldier count, and production timers |
| `PlayerControllerScript.cs` | Touch or click and drag from your building to a target |
| `PlayeSoldierSenderScript.cs` | Sends half of the soldiers along the road |
| `EnemyControllerScript.cs` | AI for one enemy colour: chooses a source and a target |
| `PathScript.cs` | Which buildings are connected by roads |
| `FortAttackScript.cs` | Fort defence fire |
| `CheckWinnerScript.cs` | Shows the win or lose panel |

## Opening the project

1. Install **Unity 5.2** (5.2.1f1) with Android Build Support from the [Unity download archive](https://unity.com/releases/editor/archive). Newer versions can open it after an automatic upgrade.
2. Open the repository folder in Unity Hub.
3. Open `Assets/Scenes/MainMenuScene.unity` and press Play.

Comments in the code are in Slovak.
