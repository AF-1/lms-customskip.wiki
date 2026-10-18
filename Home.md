Custom Skip wiki
===
<br>

Filter **rules** like "Skip artist XY" or "Skip short tracks" are grouped in filter **sets** (= group of filter rules). Filter sets and their rules are created, edited and deleted on the Custom Skip *web page*. This page is about **using** filter sets.

## Contents

- [Primary and secondary filter sets](#primary-and-secondary-filter-sets)
  - [Primary filter set](#primary-filter-set)
  - [Secondary filter set](#secondary-filter-set)
- [Dynamic Playlists](#dynamic-playlists)
  - [After an LMS restart](#after-an-lms-restart)
- [Only filter dynamic playlist tracks](#only-filter-dynamic-playlist-tracks)
- [External API](#external-api)
  - [1. Basics](#1-basics)
  - [2. Reference](#2-reference)
  - [3. Typical workflow](#3-typical-workflow)
  - [4. Notes](#4-notes)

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

This section describes the commands that apps and scripts can use to **list**, **enable** and **disable** Custom Skip filter sets through the LMS JSON-RPC interface. Filter sets and filter rules are still created, edited and deleted on the Custom Skip web page; this is not part of the API.

**`filtersets` requires Custom Skip 3.7.7 or newer.** The other commands exist in older versions, too.

### 1. Basics

#### Transport: LMS JSON-RPC

All commands are sent through the LMS JSON-RPC interface (`slim.request`):

```
POST http://<lms-host>:9000/jsonrpc.js
Content-Type: application/json
```

```json
{
    "id": 1,
    "method": "slim.request",
    "params": [
        "aa:bb:cc:dd:ee:ff",
        ["customskip", "filtersets"]
    ]
}
```

- The first element of `params` is the **player ID** (the player's MAC address as known by LMS). All commands except `filtersets` need a player.
- The second element is the request as an array: `"customskip"`, then the command and its parameters.
- If password protection is enabled in LMS, send HTTP Basic authentication as for any other LMS JSON-RPC call.

LMS answers with the request data plus a `result` object. The examples below show only the request array and the `result` object.

The same call with curl:

```bash
curl -s -X POST http://lms.local:9000/jsonrpc.js -H "Content-Type: application/json" -d '{"id":1,"method":"slim.request","params":["aa:bb:cc:dd:ee:ff",["customskip","filtersets"]]}'
```

On the LMS CLI (telnet) the same commands work with the player ID as prefix, for example `aa:bb:cc:dd:ee:ff customskip setfilter defaultfilterset.cs.xml`.

#### Players and sync groups

Primary and secondary filter sets belong to a player. If the player is synced, the commands apply to the sync master of the group.

#### Errors

If a request fails (unknown player, unknown filter set, missing file name), LMS closes the HTTP connection **without a JSON response body** and writes the reason to the server log. Treat a failed HTTP request or a closed connection as an error and check the LMS server log.

<br>

### 2. Reference

| Command | Player | What it does |
| --- | --- | --- |
| [filtersets](#filtersets) | optional | lists all filter sets, with the active primary and secondary filter set if a player is given |
| [setfilter](#setfilter) | required | enables a filter set as the **primary** filter set |
| [clearfilter](#clearfilter) | required | disables the primary **and** the secondary filter set |
| [setsecondaryfilter](#setsecondaryfilter) | required | enables a filter set as the **secondary** filter set |
| [clearsecondaryfilter](#clearsecondaryfilter) | required | disables the secondary filter set only |

#### filtersets

Returns all filter sets, sorted by name (case-insensitive).

Request (with player):

```json
["customskip", "filtersets"]
```

Without a player (for example to show the available filter sets before a player is chosen) send `"-"` as player ID. The fields `primary` and `secondary` are then not part of the response.

Result (example):

```json
{
    "count": 2,
    "filtersets_loop": [
        {
            "id": "defaultfilterset.cs.xml",
            "name": "Default",
            "rulecount": 3,
            "dplonly": 0,
            "hasexceptions": 0,
            "primary": 1,
            "secondary": 0
        },
        {
            "id": "mytestfilterset.cs.xml",
            "name": "Some test filter set",
            "rulecount": 5,
            "dplonly": 1,
            "hasexceptions": 1,
            "primary": 0,
            "secondary": 1
        }
    ]
}
```

| Field | Meaning |
| --- | --- |
| `count` | number of filter sets |
| `id` | the file name of the filter set, **exactly** the value that `setfilter` and `setsecondaryfilter` expect |
| `name` | display name of the filter set |
| `rulecount` | number of filter rules in the filter set |
| `dplonly` | `1` if the filter set has the option *Use only with Dynamic Playlists*: it filters only while a dynamic playlist is active on the player |
| `hasexceptions` | `1` if the filter set has at least one exception option (a minimum star rating, favourite tracks or tracks on the same album as the previous/next track are not skipped) |
| `primary` | only with a player: `1` if this is the player's active primary filter set |
| `secondary` | only with a player: `1` if this is the player's active secondary filter set |

Notes:

- The list is read from the filter set files on every call. Changes made on the web page show up right away.
- There is no paging. The list contains all filter sets.
- The list contains no filter rules. Filter rules are managed on the web page.

#### setfilter

Enables a filter set as the primary filter set of the player. Any active secondary filter set is disabled.

```json
["customskip", "setfilter", "defaultfilterset.cs.xml"]
```

Result: `{"filter": "defaultfilterset.cs.xml"}`

The request fails if the file name is missing or no filter set with this file name exists. The primary filter set is remembered by LMS, also after a restart.

#### clearfilter

Disables the primary filter set of the player. The secondary filter set is disabled, too.

```json
["customskip", "clearfilter"]
```

Result: an empty `result` object.

#### setsecondaryfilter

Enables a filter set as the secondary filter set of the player. Its rules are evaluated in addition to the rules of the primary filter set. The primary filter set is not changed.

```json
["customskip", "setsecondaryfilter", "mytestfilterset.cs.xml"]
```

Result: `{"filter": "mytestfilterset.cs.xml"}`

The request fails if the file name is missing or no filter set with this file name exists.

#### clearsecondaryfilter

Disables the secondary filter set of the player. The primary filter set is not changed.

```json
["customskip", "clearsecondaryfilter"]
```

Result: an empty `result` object. A file name is accepted but ignored.

<br>

### 3. Typical workflow

1. Call `filtersets` with the player ID. Show the filter sets (they are already sorted by `name`) and mark the ones with `primary` or `secondary` set to `1`.
2. The user picks a filter set. Send its `id` **unchanged** to `setfilter` (primary) or `setsecondaryfilter` (secondary).
3. If you need both, call `setfilter` **first** and then `setsecondaryfilter`: `setfilter` disables a secondary filter set.
4. Call `filtersets` again to refresh your display (or use the `filter` value of the response if you only need to confirm the new filter set).
5. To disable, call `clearsecondaryfilter` (secondary only) or `clearfilter` (primary and secondary).
6. Filter sets with `dplonly` set to `1` only filter while a dynamic playlist is active on the player. You may want to show that in your app.

<br>

### 4. Notes

- **File names are exact.** Use the `id` exactly as returned (case-sensitive, with `.cs.xml`).
- **Primary vs. secondary persistence.** The primary filter set is remembered per player, also after an LMS restart. A secondary filter set enabled by an app is **not** remembered: after an LMS restart it is gone and your app has to enable it again. Only a secondary filter set enabled by a dynamic playlist is restored, see [After an LMS restart](#after-an-lms-restart).
- **State can change behind your back.** Users can change the filter sets on the web page or the player menu, and dynamic playlists enable and disable secondary filter sets themselves. Call `filtersets` again whenever you need the current state.
- **A successful response doesn't tell you whether tracks are skipped.** It only confirms that the filter set was enabled.
- **Errors.** A failed request closes the HTTP connection without a JSON body. The reason is in the LMS server log.