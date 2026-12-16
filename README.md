# journalism-unity
Unity implementation of Journalism Game

# Logging Event Schema

## Progression

level_begin(level_id)

    Level 6 is for the credits

begin_story(level_id, snippits_available[])

level_complete(level_id, snippits_used[], alignment_score, quality_score)

## Player Events

choose_node(node_id)

advance_script(node_id)

view_status

close_status

view_story

close_story

view_editor_notes

close_editor_notes

add_snippit_to_story(snippit_id, story_slot)

delete_snppit_from_story(snippit_id, story_slot)

## Game and Feedback Events

display_node(node_id)

display_choices(choices[node_id, choice_text, destination_node_id])

## OGD 1.0 Data Schema

Headlines logs through `com.fieldday.opengamedata-unity` 3.0.0-rc1, which emits the **OpenGameData
Event Standard Schema 1.0**. The endpoint and schema version are inherited from the module and are
not set by this game.

### Elements sent with every event

| Element | Source | Notes |
| --- | --- | --- |
| `game_id` | `m_AppId` (`JOURNALISM`) | required |
| `session_id` | logger | required |
| `timestamp` | logger | required |
| `source_version` / `game_version` | `m_AppVersion` | required |
| `schema_version` | module | required, inherited |
| `log_version` | `ClientLogVersion` | required |
| `session_sequence_index`, `game_time` | logger | sequencing |
| `event_id` | `OGDEventCodes` | **new** — standard catalog code |
| `event_name` / `event_data` | call site | unchanged |
| `game_state` | `UpdateGameState()` | `level`, `current_stats`, `location` |
| `game_segment` | `UpdateGameSegment()` | **new** — `level`, `story` |
| `player_history` | `UpdatePlayerHistory()` | **new** — `sessions`, `levels_done` (per request) |

`event_id` costs nothing on the wire: under schema 1.0 the logger already sends `event_id` on every
event, defaulting to `9999` ("logged without an event id", `OGDLog.cs:813-816`), so using a real
four-digit catalog code is a like-for-like swap. Measured at **+0 bytes**.

Codes are defined in `OGDEventCodes.cs` next to the analytics service, which **aliases** the
generated catalog (`OGD.OGDEvents`) rather than hard-coding integers, so catalog changes arrive
with the next package bump instead of drifting silently.

`game_segment` is held to two short scalars because it rides **every** event — each field is paid
on every event. `player_history` rides the upload header once per **request** under schema 1.0
(`OGDLog.cs:745-747`), not once per event, but it repeats on every flush, so it is held to two
small cumulative counters.

### `event_id` mapping

**All 52** of Headlines' event names now map to a standard type. `game_error` and `load_error` map to
the standard's **Error & Diagnostic family (1700–1799)**, added to the event standard for exactly this
purpose (see *Error codes* below) — they were the only two left at 9999.

Note that `game_error`'s handler registration is currently commented out in `AnalyticsService`
(`// CrashHandler.OnCrash += OnCrash;`), as is `load_error`'s
(`// NetworkStats.OnError.Register(OnNetworkError);`). Both codes are therefore wired but **dormant**
until those registrations are restored; this PR does not restore them, since re-enabling crash
reporting is a separate decision from coding it correctly.

| Event | `event_id` | Standard type |
| --- | --- | --- |
| `new_game` | 1100 | SessionStarted |
| `continue_game` | 1102 | SessionResumed |
| `game_error` | 1700 | RuntimeError |
| `load_error` | 1701 | ResourceLoadFailed |
| `continue_choice_click`, `display_text_dialog`, `text_click` | 2113 | AdvanceDialog |
| `display_choices` | 2115 | ChoicesDisplayed |
| `action_choice_click`, `fallback_choice_click`, `hub_choice_click`, `location_choice_click`, `once_choice_click`, `time_choice_click` | 2116 | ChoiceSelected |
| `display_feedback_dialog` | 2310 | StartPositiveFeedback |
| `start_endgame` | 3001 | EndGlobalSegment |
| `start_level` | 3100 | StartSegmentLevel |
| `complete_level` | 3101 | EndSegmentLevel |
| `level_fail` | 3102 | AbandonSegmentLevel |
| `reached_checkpoint` | 3201 | EndSegmentQuestObjective |
| `resumed_checkpoint` | 3203 | ResumeSegmentQuestObjective |
| `change_location` | 3300 | EnterRegion |
| `place_snippet` | 4101 | PlaceObjectValid |
| `remove_snippet` | 4103 | RemoveObject |
| `select_snippet`, `story_click` | 4200 | SelectObject |
| `time_elapsed` | 4406 | AdvanceTime |
| `snippet_received` | 4503 | Collect |
| `editor_notes_open`, `open_choice_map`, `open_impact_map`, `open_map_tab`, `open_notebook`, `open_stats_tab` | 4701 | OpenInterface |
| `close_impact_map`, `close_map_tab`, `close_notebook`, `close_stats_tab`, `editor_notes_close` | 4702 | CloseInterface |
| `stat_update` | 7122 | UpdateCounter |
| `unlocked_notebook` | 7400 | RevealInformation |
| `display_breakdown_dialog`, `display_published_story`, `display_snippet_quality_dialog`, `open_timer`, `show_popup_image` | 7500 | DisplayInterfaceElement |
| `close_published_story`, `close_timer` | 7501 | HideInterfaceElement |
| `change_background_image`, `story_updated` | 7502 | UpdateInterfaceElement |
| `time_limit_assigned` | 7600 | StartSystemSignal |
| `time_expired` | 7601 | EndSystemSignal |

### Measured cost

Serializer-accurate computation against the rc1 serializer (no local Unity, so a computation, not a
capture), over a 285-event representative session derived from this file's actual call sites:
**+18.21% worst case** (+13.46% at 5 events/request), inside the +20% budget — the thinnest margin
of this batch, so the fallback (dropping `player_history`, ~+13% worst) is recorded on the card.
Per-field at 5 events/request: `event_id` **+0 B**, `+game_segment` +20,200 B,
`+player_history` +23,848 B.

#### Error codes

Retiring `game_error` / `load_error` from the 9999 default onto 1700 / 1701 costs **+0 bytes, +0.0000%**
— re-measured, not assumed. Both the placeholder and the catalog code are four digits, so the JSON is
the same width; but since the stream is base64-encoded and then URI-escaped (`+` and `/` each expand
to three bytes), equal JSON width does not automatically mean equal wire bytes, so it was measured
through the full path.

| events/request | baseline B | with 1700/1701 | delta |
| --- | --- | --- | --- |
| 1 | 67,170 | 67,170 | **+0 B / +0.0000%** |
| 3 | 66,582 | 66,582 | **+0 B / +0.0000%** |
| 5 | 66,008 | 66,008 | **+0 B / +0.0000%** |
| 10 | 65,986 | 65,986 | **+0 B / +0.0000%** |

In isolation: `game_error` 398 B → 398 B, `load_error` 318 B → 318 B. The harness was control-tested
with 3- and 5-digit ids, confirming it does detect `event_id` width changes and that the zero above is
a real result rather than a measurement that ignores the field.

This leaves the enrichment PR's **+18.21% worst case unchanged** — still the thinnest margin of the
batch, and still inside the +20% budget, because these codes add nothing.

The event standard's Error & Diagnostic family must land before these codes resolve — see the PR.
