# oscairn.widget-data: numbers for a layout's custom widgets

| | |
| --- | --- |
| ID | `OSCAIRN_EXT_WIDGET_DATA` = `"oscairn.widget-data/draft-1"`, a plugin extension and a host extension |
| Header | [`widget-data.h`](../include/oscairn-clap/widget-data.h) |
| Design | Oscairn [RFC 0051](https://github.com/oscairn/oscairn/blob/main/docs/rfcs/0051-layout-widgets-and-tabs.md#data-from-the-plugin) |
| Example | None yet: Oscairn's test plugin (`core/clap-host/tests/Fixture.cpp`) offers feeds |

For plugins whose layout files draw custom widgets. A widget's language has arithmetic but not the
plugin's laws, so the plugin computes the numbers (an envelope's curve through its own segment law,
a filter's response, a wavetable's frame) and the widget only draws them. Each named list of floats
is a **feed**; a layout's `widget` element names the feeds it draws in `data`. What the numbers mean
is between the plugin and its widget.

Feeds are pictures, never state: what a Performance must keep is a parameter or in the state.
Positions that move with every block (a voice's place on its envelope, a playhead) are not feeds.

## Who implements what

| Side | Implements |
| --- | --- |
| Plugin | `oscairn_plugin_widget_data_t`: `feed_count`, `feed`, `feed_read`, all three |
| Host | `oscairn_host_widget_data_t`: `feed_changed` |

## Calls

- **`feed_count(plugin)`, `feed(plugin, index, &info)`**, main thread, once, after `init`: the feeds
  are the same for the plugin's whole life. `info` holds the feed's `id`, its `name`, the most
  floats it gives (`max_length`) and what it `follows`.
- **`feed_read(plugin, feed_id, out, capacity)`**, main thread: write the current numbers, at most
  `capacity` (the feed's `max_length`), and return how many. It may run beside `process()`, so
  numbers `process()` writes need the plugin's own hand-over (an atomic, a triple buffer), never a
  lock the audio thread takes. The host reads a feed only while a widget that names it is shown, at
  most 30 times a second.
- **`feed_changed(host, feed_id)`**, any thread, `process()` included: the feed's numbers changed.
  It only sets a flag; the host reads the feed later, once however often it was called.

| `follows` | The host reads the feed again |
| --- | --- |
| `OSCAIRN_FEED_FOLLOWS_PARAMETERS` (and values it does not know) | by itself, while it is shown |
| `OSCAIRN_FEED_FOLLOWS_STATE` | only after `feed_changed` |

Be quick in `feed_read`: Oscairn waits 50 ms for a plugin in a worker process. Past that the widget
keeps its last numbers, and other main-thread requests to the plugin wait for the read to end.

## Limits

| Constant | Value |
| --- | --- |
| `OSCAIRN_WIDGET_DATA_MAX_FEEDS` | 16 feeds; the host reads no more |
| `OSCAIRN_WIDGET_DATA_MAX_LENGTH` | 4,096 floats in one feed |
| `OSCAIRN_WIDGET_DATA_MAX_TOTAL` | 16,384 floats in all of a plugin's feeds |

The host leaves out a feed with an empty name, with a name or an ID another has already, with a
`max_length` of 0 or over the limit, or that takes the total over its limit. A number that is not
finite reaches the widget as 0. A plugin that offers the extension without all three functions is
refused.

## Without it

A widget still draws from its parameters' values; a feed the plugin does not offer stays empty, and
a number past a feed's end reads as 0.

## Minimal example

```cpp
#include <oscairn-clap/widget-data.h>

static const oscairn_plugin_widget_data_t widgetData{
    [](const clap_plugin_t*) -> uint32_t { return 1; },
    [](const clap_plugin_t*, uint32_t index, oscairn_feed_info_t* info) -> bool {
        if (index != 0) return false;
        *info = {};
        info->id = 1;
        std::strcpy(info->name, "curve"); // the layout's "data": ["curve"]
        info->max_length = 64;
        info->follows = OSCAIRN_FEED_FOLLOWS_PARAMETERS;
        return true;
    },
    [](const clap_plugin_t* plugin, clap_id, float* out, uint32_t capacity) -> uint32_t {
        const uint32_t n = std::min(capacity, 64u);
        for (uint32_t i = 0; i < n; ++i) out[i] = envelopeAt(plugin, float(i) / 63.f); // your own law
        return n;
    }};

// in get_extension:
if (!std::strcmp(id, OSCAIRN_EXT_WIDGET_DATA)) return &widgetData;
```

## Testing

- With a mock host, call `feed_count` and `feed` after `init`, then `feed_read` with the feed's
  `max_length`; change a parameter and check that the numbers follow it.
- In Oscairn, `widgets.data` on the control interface reads a node's feeds by name.
- Oscairn's tests: `widget-data` (`core/engine/tests/widget_data.cpp`).

## Draft history

- **draft-1**: the first.
