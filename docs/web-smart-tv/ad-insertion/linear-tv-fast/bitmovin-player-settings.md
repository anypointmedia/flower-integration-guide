---
sidebar_position: 3
---

# Bitmovin Player Settings

When you play DASH linear channels with Bitmovin Player on Smart TVs (Samsung Tizen, LG webOS), a black screen can appear at the start and end of a linear ad break, when playback switches between the channel and the ad.

Applying both settings requires Bitmovin Player Web 8.215.0 or later.

To prevent it, apply both settings below. Keep your existing `tweaks` and `options` values.

1. In the player configuration, set `tweaks.dash_clear_buffers_on_period_switches` to `false`.
2. In the `options` of the source passed to `player.load()`, add a `shouldRecreateSourceBuffersOnPeriodSwitch` callback that returns `false` when playback switches to or from a Flower ad period, and returns `suggestion` otherwise. Flower ad period IDs start with `ad-`.

:::caution Apply both settings
If you add only the callback, a black screen can appear at every period switch, including during channel playback.
:::

```javascript
const player = new bitmovin.player.Player(container, {
    key: '<BITMOVIN_PLAYER_LICENSE_KEY>',
    // ...keep your existing PlayerConfig settings
    tweaks: {
        // ...keep your existing tweaks
        dash_clear_buffers_on_period_switches: false,
    },
});

// Flower ad period IDs start with 'ad-'.
function isFlowerAdPeriod(periodInfo) {
    return periodInfo.periodId.startsWith('ad-');
}

player.load({
    dash: changedChannelUrl, // URL returned by changeChannelUrl()
    options: {
        // ...keep your existing options
        shouldRecreateSourceBuffersOnPeriodSwitch(sourcePeriodInfo, targetPeriodInfo, suggestion) {
            if (isFlowerAdPeriod(sourcePeriodInfo) || isFlowerAdPeriod(targetPeriodInfo)) {
                return false;
            }
            return suggestion;
        },
    },
});
```

Add these `options` to every `player.load()` call that loads the URL returned by `changeChannelUrl()`, including the load after a pre-roll and the restart after `onError()`.

## References

*   Bitmovin Player: [TweaksConfig.dash_clear_buffers_on_period_switches](https://cdn.bitmovin.com/player/web/8/docs/interfaces/Core.TweaksConfig.html)
*   Bitmovin Player: [SourceConfigOptions.shouldRecreateSourceBuffersOnPeriodSwitch](https://cdn.bitmovin.com/player/web/8/docs/interfaces/Core.SourceConfigOptions.html)
