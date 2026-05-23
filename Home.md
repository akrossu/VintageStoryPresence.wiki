Welcome! this is the how2basic of customization for [Vintage Story Presence](https://mods.vintagestory.at/vintagestorypresence)

If you are a **server owner** or **modpack creator**, please navigate to either the [For Modpack Creators](https://github.com/akrossu/VintageStoryPresence/wiki/For-Modpack-Creators) section or [For Server Owners](https://github.com/akrossu/VintageStoryPresence/wiki/For-Server-Owners) for particular use cases.

<br>

To start off with, this is the basic anatomy of Discord RPC
<div align="center"><img width="900" alt="image" src="https://github.com/user-attachments/assets/cdd9b6bf-1537-4a39-b970-4ccd5bd784ab" /></div>

The two most accessible options are `details` and `state`. There are a plethory of included options to choose from for creating your own RPC display!

> [!IMPORTANT]  
> New commands are still being added and will update, see [issue/8](https://github.com/akrossu/VintageStoryPresence/issues/8) to keep up with developments.

- ~~`PlayerName`: Your character name that can be changed, not your unique player ID~~
- ~~`ServerName`: Server Name~~
- ~~`WorldName`: World Name~~
- `PlayerMode`: The current player mode such as Singleplayer or Multiplayer
- `PlayerModeFormatted`: If you are the only player, it will display "Solo", if more than 1, it will display "with x other(s)"
- `PlayerCount`: Current total online players
- `PlayerCountFormatted`: Redundant PlayerModeFormatted
- `GameMode`: The current gamemode such as Survival, Creative, etc.

To use these options within your display, simply surround them with double brakets `This is me! {{PlayerName}}`. This will show `This is me! akross` for example.

The only fields these text properties apply to are:
- Details
- State
- Large Image Text (hover)
- Small Image Text (hover)

> [!NOTE]  
> Further support for parties is coming, but I want to add content and formatting first. (This also may come with server side support :3)

<br>

<div align="center">

Thank you for using the mod! ![](https://cdn.7tv.app/emote/01JF5DKZ8XEVT0QN3GH8F7ZGYX/1x.png)

</div>
