# RazeDataset

2,278 of my own Rocket League replays from online 1v1, 2v2 and 3v3 games, 2024-11-02 to 2026-12-14.
Standard Soccar only: no extra modes (Hoops, Rumble, Dropshot, Snow Day, Heatseeker or other limited-time
modes), no mutators, no private or offline matches, standard ball and standard-shaped arenas.

## Download

The replays are in this repo's `1v1/`, `2v2/` and `3v3/` folders, and in its [Releases](../../releases) as three
zips, one per mode (quicker than cloning the repo):

| Mode | Replays | of them tournament games | Zip |
|---|---|---|---|
| 1v1 | 412 | 4 | RazeDataset-1v1.zip (235 MB) |
| 2v2 | 1,800 | 50 | RazeDataset-2v2.zip (1738 MB) |
| 3v3 | 66 | 14 | RazeDataset-3v3.zip (83 MB) |
| **All** | **2,278** | **68** | 2,056 MB |

Each zip unpacks to a folder of `.replay` files named by the game's replay ID, readable by any Rocket League
replay parser (for example boxcars / rrrocket, carball, or Rocket League itself).

## What was kept

From every replay saved on my PC, a game is in this set when its replay header says:

- **Match type** Online (casual or ranked) or Tournament.
- **Team size** 1, 2 or 3.
- **Game mode** standard Soccar only, and the **standard ball** (`Ball_Default`); games with any other ball
  (event or limited-time balls, Heatseeker, Puck, Hoops, and so on) are out.
- **Arena** a standard-shaped field (Rocket Labs arenas are out).
- The file is a full game (a few near-empty replays of games that ended at once are out).

Some 2v2 and 3v3 games list more players than the team size: someone left and was replaced during the game.

## index.json

One entry per replay: `file` (path inside the zips), `mode`, `match` (online or tournament), `map`
(the game's internal map name), `date` (when the game was played) and `players` (players listed in the
replay, including any who left).

## Maps

street_p (159), FF_Dusk_P (117), cs_p (114), STADIUM_10A_P (113), cs_day_p (111), UF_Day_P (91), Outlaw_Oasis_P (89), NeoTokyo_Arcade_P (87), Wasteland_GRS_P (83), Farm_GRS_P (81), EuroStadium_P (69), stadium_day_p (68), Stadium_P (65), TrainStation_Night_P (59), CHN_Stadium_P (55), EuroStadium_Rainy_P (55), mall_day_p (53), Park_Night_P (52), NeoTokyo_Standard_P (51), EuroStadium_Night_P (50), Park_P (49), Stadium_Foggy_P (48), TrainStation_P (48), UtopiaStadium_Lux_P (47), Underwater_P (47), EuroStadium_Dusk_P (47), UtopiaStadium_Dusk_P (44), UtopiaStadium_P (44), Park_Rainy_P (42), Underwater_GRS_P (42), CHN_Stadium_Day_P (40), Beach_Night_GRS_P (35), TrainStation_Dawn_P (34), Paname_Dusk_P (30), Woods_Night_P (29), woods_p (15), UF_Night_P (7), eurostadium_snownight_p (3), Stadium_Winter_P (2), Stadium_Race_Day_p (1), outlaw_p (1), beach_night_p (1)

## Privacy

Replays include every player's in-game name and platform account ID, as Rocket League saves them. They
contain no text chat.

## License

[CC0 1.0](LICENSE): public domain. Use them for anything, no credit needed.
