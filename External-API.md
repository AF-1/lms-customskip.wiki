This page describes the commands that apps and scripts can use through the LMS JSON-RPC interface to **list**, **enable** and **disable** Custom Skip filter sets and to **add filter rules** to a filter set. Creating filter sets, editing and deleting filter rules is still done on the Custom Skip web page; this is not part of the API.

How filter sets work is explained on the [How Custom Skip works](How-Custom-Skip-works).

See also: [all plugins with an external API](https://github.com/AF-1/sobras/wiki/External-API-Overview)

**`addfilterrule` requires Custom Skip 3.7.9 or newer. `filtersets` requires Custom Skip 3.7.7 or newer.** The other commands exist in older versions, too.

## Contents

- [1. Basics](#1-basics)
  - [Players and sync groups](#players-and-sync-groups)
  - [Errors](#errors)
- [2. Reference](#2-reference)
  - [filtersets](#filtersets)
  - [setfilter](#setfilter)
  - [clearfilter](#clearfilter)
  - [setsecondaryfilter](#setsecondaryfilter)
  - [clearsecondaryfilter](#clearsecondaryfilter)
  - [addfilterrule](#addfilterrule)
- [3. Typical workflows](#3-typical-workflows)
  - [Enable and disable filter sets](#enable-and-disable-filter-sets)
  - ["Skip this ..." in an app](#skip-this--in-an-app)
- [4. Notes](#4-notes)

<br><br>

## 1. Basics

All commands are sent as `["customskip", <command>, <parameters>]` with the player ID as the first `params` element. `filtersets` and `addfilterrule` also work without a player (send `"-"`), all other commands need a player. The examples below show only the request array and the `result` object.

### Players and sync groups

Primary and secondary filter sets belong to a player. If the player is synced, the commands apply to the sync master of the group.

### Errors

If a request fails (unknown player, unknown filter set, missing file name, invalid parameter), LMS closes the HTTP connection **without a JSON response body** and writes the reason to the server log. Treat a failed HTTP request or a closed connection as an error and check the LMS server log.

The only exception is `addfilterrule` if the object you asked to skip cannot be found: it answers with a normal `result` that contains an `error` message instead, see [addfilterrule](#addfilterrule).

<br>

## 2. Reference

| Command | Player | What it does |
| --- | --- | --- |
| [filtersets](#filtersets) | optional | lists all filter sets, with the active primary and secondary filter set if a player is given |
| [setfilter](#setfilter) | required | enables a filter set as the **primary** filter set |
| [clearfilter](#clearfilter) | required | disables the primary **and** the secondary filter set |
| [setsecondaryfilter](#setsecondaryfilter) | required | enables a filter set as the **secondary** filter set |
| [clearsecondaryfilter](#clearsecondaryfilter) | required | disables the secondary filter set only |
| [addfilterrule](#addfilterrule) | optional | adds a "skip this track/artist/album/work/genre/year/playlist" rule to a filter set |

### filtersets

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
| `id` | the file name of the filter set, **exactly** the value that `setfilter`, `setsecondaryfilter` and the `filter` parameter of `addfilterrule` expect |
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

<br>

### setfilter

Enables a filter set as the primary filter set of the player. Any active secondary filter set is disabled.

```json
["customskip", "setfilter", "defaultfilterset.cs.xml"]
```

Result: `{"filter": "defaultfilterset.cs.xml"}`

The request fails if the file name is missing or no filter set with this file name exists. The primary filter set is remembered by LMS, also after a restart.

<br>

### clearfilter

Disables the primary filter set of the player. The secondary filter set is disabled, too.

```json
["customskip", "clearfilter"]
```

Result: an empty `result` object.

<br>

### setsecondaryfilter

Enables a filter set as the secondary filter set of the player. Its rules are evaluated in addition to the rules of the primary filter set. The primary filter set is not changed.

```json
["customskip", "setsecondaryfilter", "mytestfilterset.cs.xml"]
```

Result: `{"filter": "mytestfilterset.cs.xml"}`

The request fails if the file name is missing or no filter set with this file name exists.

<br>

### clearsecondaryfilter

Disables the secondary filter set of the player. The primary filter set is not changed.

```json
["customskip", "clearsecondaryfilter"]
```

Result: an empty `result` object. A file name is accepted but ignored.

<br>

### addfilterrule

Adds a rule to a filter set that skips a track, an artist, an album, a work, a genre, a year or the tracks of a static playlist. These are the same rules that the *Skip this ...* entries in the LMS context menus create.

```json
["customskip", "addfilterrule", "filtertype:album", "album_id:42"]
```

Result:

```json
{
    "filter": "defaultfilterset.cs.xml",
    "filtertype": "album",
    "rulecount": 4
}
```

Parameters:

| Parameter | Required | Meaning |
| --- | --- | --- |
| `filtertype` | yes | what to skip: `track`, `artist`, `album`, `work`, `genre`, `year` or `playlist` |
| *object ID* | yes | the object to skip, see the table below |
| `filter` | no | file name (`id` from `filtersets`) of the filter set that receives the rule, see below |
| `percentage` | no | probability of skipping in percent, a whole number from `1` to `100`. Default: `100` |
| `validfor` | no | the rule applies for this many seconds from now, a whole number. `0` or omitted: forever |

The object ID parameter depends on `filtertype`:

| `filtertype` | Parameters | What the rule skips |
| --- | --- | --- |
| `track` | `track_id` | this track |
| `artist` | `artist_id` | tracks by this artist |
| `album` | `album_id` | tracks of this album |
| `work` | `work_id` and `album_id`, optional `performance` | tracks of this work on this album (LMS 9.0 or newer) |
| `genre` | `genre_id` | tracks of this genre |
| `year` | `year` | tracks from this year |
| `playlist` | `playlist_id` | tracks from this static playlist |

*Example (work):*

```json
["customskip", "addfilterrule", "filtertype:work", "work_id:7", "album_id:42", "performance:1", "percentage:50", "validfor:86400"]
```

Which filter set receives the rule:

- If you send `filter`, that filter set. It must exist.
- Otherwise, if you send a player, the active primary filter set of that player.
- Otherwise `defaultfilterset.cs.xml`.

<br>

Notes:

- The IDs are the LMS library IDs, for example from the `titles`, `artists`, `albums`, `genres`, `years`, `playlists` or `works` queries. They are only used to look up the object. The rule itself stores the track URL, the artist/album/genre/playlist/work name, or the year, so it keeps working after a library rescan.
- Percentage: the web page offers `100`, `75`, `50` and `25`. Please use these values so that the rule can also be shown properly on the web page.
- `validfor` is relative: `86400` means 24 hours from now. The rule stores the resulting end time.
- The rule is saved in the filter set file right away. There is no check for duplicates: sending the same request twice adds two identical rules. To remove a rule, use the web page.
- `rulecount` is the number of filter rules in the filter set **after** the rule was added.
- **Not skipped, even on request:** *Various Artists*, and remote tracks that are not part of an online library in LMS.

Failures:

- If the object cannot be found (unknown ID, *Various Artists*, remote track, work without a valid `album_id`), the request ends normally but the result contains an `error` message and no rule is added:

```json
{
    "error": "Could not resolve album: album_id = 123"
}
```

- If `filtertype` is missing or unknown, the filter set does not exist, or `percentage` or `validfor` are invalid, the connection is closed without a response body, see [Errors](#errors).

<br>

## 3. Typical workflows

### Enable and disable filter sets

1. Call `filtersets` with the player ID. Show the filter sets (they are already sorted by `name`) and mark the ones with `primary` or `secondary` set to `1`.
2. The user picks a filter set. Send its `id` **unchanged** to `setfilter` (primary) or `setsecondaryfilter` (secondary).
3. If you need both, call `setfilter` **first** and then `setsecondaryfilter`: `setfilter` disables a secondary filter set.
4. Call `filtersets` again to refresh your display (or use the `filter` value of the response if you only need to confirm the new filter set).
5. To disable, call `clearsecondaryfilter` (secondary only) or `clearfilter` (primary and secondary).
6. Filter sets with `dplonly` set to `1` only filter while a dynamic playlist is active on the player. You may want to show that in your app.

### "Skip this ..." in an app

1. Take the ID of the track, artist, album, genre, year or playlist that is shown in your app (for works: `work_id` and `album_id`).
2. Send `addfilterrule` with the matching `filtertype` and the player ID. The rule goes into the player's active primary filter set.
3. Optionally let the user choose a skip probability (`percentage`) or a time limit (`validfor`), for example *skip for the next 24 hours*.
4. If the result contains `error`, show the message or hide the "Skip" action for this item.

<br>

## 4. Notes

- **File names are exact.** Use the `id` exactly as returned (case-sensitive, with `.cs.xml`).
- **Primary vs. secondary persistence.** The primary filter set is remembered per player, also after an LMS restart. A secondary filter set enabled by an app is **not** remembered: after an LMS restart it is gone and your app has to enable it again. Only a secondary filter set enabled by a dynamic playlist is restored, see [After an LMS restart](How-Custom-Skip-works#after-an-lms-restart).
- **State can change behind your back.** Users can change the filter sets on the web page or the player menu, and dynamic playlists enable and disable secondary filter sets themselves. Call `filtersets` again whenever you need the current state.
- **A successful response doesn't tell you whether tracks are skipped.** It only confirms that the filter set was enabled or that the rule was added.
- **Rules added with `addfilterrule` land in the filter set of the moment.** If the user changes the primary filter set later, the rule stays in the filter set it was added to.
