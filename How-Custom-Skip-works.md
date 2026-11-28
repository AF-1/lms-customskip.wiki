How Custom Skip works
===
<br>

Filter **rules** like "Skip artist XY" or "Skip short tracks" are grouped in filter **sets** (= group of filter rules). Filter sets and their rules are created, edited and deleted on the Custom Skip *web page*. Simple *skip this ...* rules can also be added from [context menus](#adding-filter-rules-from-context-menus). This page is about **using** filter sets.

## Contents

- [Primary and secondary filter sets](#primary-and-secondary-filter-sets)
  - [Primary filter set](#primary-filter-set)
  - [Secondary filter set](#secondary-filter-set)
- [Adding filter rules from context menus](#adding-filter-rules-from-context-menus)
- [Dynamic Playlists](#dynamic-playlists)
  - [After an LMS restart](#after-an-lms-restart)
- [Only filter dynamic playlist tracks](#only-filter-dynamic-playlist-tracks)
- [External API](#external-api)

<br><br>

## Primary and secondary filter sets

### Primary filter set

On the *web page* you can set a **primary** filter set (by clicking on the name of a filter set) that will *always* filter tracks. The name of the currently active primary filter set is displayed at the top. The primary filter set is remembered for each player, also after an LMS restart.<br>
Since the **active *primary*** filter set will filter tracks **globally** (= always) you'll want to include only a few rather *general* filter rules like *filter all tracks shorter than 90 seconds* or *filter all tracks with the word never in their comment tag*.<br>

You can also use **CLI commands** to enable/disable the *primary* filter set:<br>
- `customskip setfilter defaultfilterset.cs.xml` to enable the filter set called *defaultfilterset.cs.xml*
- `customskip clearfilter` to disable the primary filter set.

Please note:
- You have to use the **complete *file* name** (incl. the file extension **.cs.xml**).
- The file name is **case-sensitive**. Custom Skip would consider ***TEST**.cs.xml* and ***test**.cs.xml* two different filter sets.

<br>

**Important:** Changing or disabling the *primary* filter set will also **disable** any active *secondary* filter set!
<br><br><br>

### Secondary filter set

You can enable a **second(ary) filter set** whose rules will be evaluated/executed **in addition to the rules of the active primary filter set** (if there is an active primary filter enabled for your client/player). Secondary Custom Skip filter sets are enabled/disabled with a CLI command:<br>

- `customskip setsecondaryfilter TEST.cs.xml` will enable the filter set *TEST.cs.xml*
- `customskip clearsecondaryfilter` will disable the secondary filter set for a client. You don't need to add a file name.
<br><br>

**Important: Primary and secondary filter sets are *client-specific***. You can enable different primary and secondary filter sets for different clients. Therefore you'll have to prefix all CLI commands with the client's ID (MAC address), for example `aa:bb:cc:dd:ee:ff customskip setfilter defaultfilterset.cs.xml`.
<br><br>

A secondary filter set is normally **not** remembered when LMS restarts. The only exception is a secondary filter set that was enabled by a dynamic playlist, see [After an LMS restart](#after-an-lms-restart).
<br><br><br><br>

## Adding filter rules from context menus

Besides the web page you can add simple filter rules directly from the **context menus** (the *More* / *...* menu) of tracks, artists, albums, works (LMS 9 or newer), genres, years and static playlists. The menu entry is called, for example, **Skip this track** or **Skip this artist**. For playlists it is **Skip tracks from this playlist**.

How it works depends on the interface:

- **Web page:** the page for a new filter rule opens with the values already filled in. Check the options (for example the skip percentage and how long the rule is valid) and save.
- **Material, Jivelite, SqueezePlay and other Jive players:** pick the *skip percentage* (100%, 75%, 50% or 25%) and how long the rule should be *valid* (from 15 minutes to forever). The rule is added right away. Material displays a short confirmation, other Jivelite players simply go back in the menu.

Where the rule goes: into the player's active **primary** filter set. If the player has none, Custom Skip uses *defaultfilterset.cs.xml*.

Please note:

- Rules store the track URL, the artist/album/genre/playlist/work name or the year, **not** library IDs. They keep working after a library rescan.
- There is no entry for *Various Artists* and for remote tracks that are not part of an online library in LMS.
- The skip percentage is the probability that a matching track is skipped. If several rules match a track, the highest percentage counts.
- Rules can be edited or deleted on the web page.
- **Material:** for works, the menu currently shows *Skip this album*. This adds an **album** rule, which covers the whole album and not just the work.

**Requires Custom Skip 3.7.9 or newer.** Apps and scripts can add rules with the `addfilterrule` command, see [External API](External-API).
<br><br><br><br>

## Dynamic Playlists

Dynamic playlists can use the `PlaylistStartAction` and `PlaylistStopAction` parameters to execute one of the above CLI commands when a dynamic playlist is started or stopped.<br>
It's used to enable or disable a **secondary** Custom Skip filter set to filter tracks at playtime. Selecting a Custom Skip filter set in the *Dynamic Playlist Creator* plugin does the exact same thing: add these 2 parameters to make Custom Skip enable/disable the selected (secondary) filter set.<br>

*Example:*<br>

    -- PlaylistStartAction1:cli:customskip setsecondaryfilter TEST.cs.xml
    -- PlaylistStopAction1:cli:customskip clearsecondaryfilter

The `PlaylistStopAction` parameter to disable the selected (secondary) Custom Skip filter set is executed **as soon as the Dynamic Playlists plugin stops** adding new songs and is no longer '*active*'. So if DPL can't find more tracks matching your search criteria it stops being 'active' and disables the secondary filter on exiting. The remaining unplayed songs in your client playlist will no longer be filtered by the secondary filter set.

<br>

### After an LMS restart

If Dynamic Playlists is set to remember the active dynamic playlist, DPL continues it after an LMS restart. Custom Skip then enables the same secondary filter set again for that player, so a dynamic playlist doesn't lose its filtering when LMS restarts (for example because of a plugin update).<br>
This works only if

- the secondary filter set was enabled by the dynamic playlist itself (with `PlaylistStartAction`),
- DPL continues **that** dynamic playlist and
- the filter set still exists.

Otherwise nothing is restored. A secondary filter set that was enabled in any other way, for example with a CLI command from a script or an app, is **not** remembered.

**Requires Custom Skip 3.7.7 and Dynamic Playlists 4.7.5 or newer.** With older versions the secondary filter set is lost when LMS restarts.
<br><br><br>

## Only filter dynamic playlist tracks

If you wish to filter only tracks from active dynamic playlists, there are 2 ways:

### Using the filter set option

Filter **sets** have an option called *Use only with Dynamic Playlists*. If you check this, Custom Skip will only use this filter set if there's an **active** dynamic playlist. Don't forget to make this filter set your primary active filter set.


### Using the secondary filter set

You can select any of your filter sets that are **not** the *active primary* filter set as your *secondary* Custom Skip filter set when you create a dynamic playlist with Dynamic Playlist Creator. The Dynamic Playlists plugin will enable the selected **secondary** filter set when your dynamic playlist is started and disable it when it's no longer active.<br><br>
Result: no filtering should happen unless the Dynamic Playlists plugin is active and you told it to enable a secondary filter set.
<br><br><br>

## External API

Apps and scripts can **list**, **enable** and **disable** filter sets and **add filter rules** through the LMS JSON-RPC interface. See the [External API](External-API) page.
