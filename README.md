# Together Live

Play RimWorld Together side by side: visit each other live, go on missions, hunt a weekly beast, hold feasts, send care packages and share an outpost. Or fight for prizes on your own.

<a href="https://github.com/kamelzarandah/together-live/releases/latest/download/TogetherLive.zip"><img src="download.svg" width="360" alt="Download the mod (zip)"></a>

**This is a test version (0.4.2). What is new in it has not been tried in the game yet. Expect bugs, and copy your Saves folder before you use it:**
`%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Saves`

## Install

1. Press the button above.
2. In Steam, right-click RimWorld, then **Manage**, **Browse local files**. Open the `Mods` folder.
3. If there is an old `TogetherLive` folder, delete it. Unzip the download here, so that you get `Mods\TogetherLive\About`.
4. Start RimWorld, open **Mods**, switch on **Together Live** and put it below Harmony and RimWorld Together. Restart the game.

You need RimWorld 1.7, [Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077) and [RimWorld Together](https://steamcommunity.com/sharedfiles/filedetails/?id=3005289691) 26.11.21.1. Everybody you play with needs Together Live too: 0.4.0 and newer play together, the newest is best. No other mods or DLC are needed.

**It only works on a server that has the Together Live server part.** On other servers the Together window tells you that it is missing.

## What you can do

Everything is behind the **Together** button at the bottom.

| What | Page | How |
|---|---|---|
| Visit a friend | world map | Send a caravan to their colony, select it, press **Visit together** |
| Bring friends to where you are | Friends | Look at that map, **Invite here**. Up to 7 guests at the same time |
| Care package | Friends | **Send...**, a box with things and a note, up to 150 kg. It lands when your friend is in the game |
| Exchange student | Friends | **Send...**, a colonist to learn. They live there for 3 days and come home with what they learned |
| Missions with friends | Missions | Choose how hard, **Start**, choose your team. They pack and leave, then are there without the long road. Then **Invite here** |
| Missions on your own | Missions | **On your own**: six fights for prizes: silver, weapons and armour, implants, rare materials, artifacts, and the gauntlet, where you stop when you dare no more |
| Beast of the week | Missions | **Hunt it**. One beast for the whole server until Monday; all damage adds up, everybody who hurt it gets a trophy |
| Feast night | Life | With guests in your colony: **Hold a feast**. One meal for each person, once in 5 days |
| Couples | Life | Adults (18 and over) of two colonies who spend time near each other on visits may fall in love. Later: wedding, moving in |
| Shared outpost | Outpost | **Found one**, then **Share with...** |
| Research together | Research | Choose a partner, then **Choose project** |
| Show a place | shared map | Alt + click |

Back from a mission: **End the visit**, then page Missions, **Bring everyone home**. For loot: first **Reform caravan** on the world map.

Risk and reward (new in 0.4.2): enemies go by how strong a raid on your colony would be now. A harder fight always pays more. Each mission shows what it pays.

## Let Claude play with you

Optional, on Windows, with Claude Desktop or Claude Code.

1. In the game: Options, Mod options, Together Live, tick **Let Claude use this mod**.
2. Press **Open the folder with 'Connect Claude.cmd'** there and double-click that file.
3. Quit Claude Desktop fully and start it again (Claude Code: new session).
4. Ask: "What is going on in my RimWorld game?"

It is off until you switch it on, and the mod only listens on your own computer. What Claude looks up in your game goes to Claude, like anything you type there. You choose if Claude may act or only look. What cannot be undone always asks you first. `AI-GUIDE.md` in the download is the whole manual, written for a bot. Undo: untick the option and double-click `Disconnect Claude.cmd`.

## Good to know

- A guest's own world stands still during a visit. Nobody can save during a visit; all games save right before and right after it.
- Wounds, deaths, experience and gear come home when the visit ends properly. If the connection breaks, the guest's colonists are as they were before.
- Boxes and students are kept on the server until the friend has them and has saved.
- The outpost stands in the founder's game: friends can go there only while the founder is in the game. Guests can build, dig and harvest there, but not make zones.
- Not possible for guests yet: abilities, crafting by hand order.

Log to send when something goes wrong: `Player.log`, one folder above Saves. Our lines start with `[TogetherLive]`.

This is an unofficial add-on. It is not made or supported by the RimWorld Together team or Ludeon Studios.
