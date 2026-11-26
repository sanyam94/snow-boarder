# Snow Boarder

A 2D physics-based snowboarding game made in **Unity 2022.3.15f1**. Ride down the slope, balance your boarder and reach the finish line without crashing.

## How to play

- **Left / Right arrows** — rotate the boarder (flip and balance)
- **Up arrow** — boost speed
- Land on your board — if your head hits the snow, you crash and the level restarts
- Reach the **finish line** to complete the run

## Scripts

| Script | What it does |
|--------|--------------|
| `Assets/script/PlayerController.cs` | Rotation and speed boost |
| `Assets/script/CrashDetector.cs` | Crash effect, sound and level restart |
| `Assets/script/FinishLine.cs` | Finish effect, sound and restart |
| `Assets/script/DustTrail.cs` | Snow particles while riding on the ground |

## Getting started

1. Install **Unity 2022.3.15f1** via Unity Hub.
2. Clone this repository and add the folder in Unity Hub (**Add → Add project from disk**).
3. Open `Assets/Scenes/Level1.unity` and press Play.
