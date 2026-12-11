---
sidebar_position: 5
---

# Bitmovin Player Settings

When your app plays DRM-protected linear channels with Bitmovin Player, a black screen can appear at the start and end of a linear ad break, when playback switches between the channel and the ad.

To prevent it, set `useDrmSessionForClearPeriods` in Bitmovin Player's `TweaksConfig` to `true`. This applies whether you use `FlowerBitmovinPlayer` or pass your own Bitmovin Player to the SDK.

```kotlin
val playerConfig = PlayerConfig(
    // ...keep your existing PlayerConfig settings
    tweaksConfig = TweaksConfig(
        // ...keep your existing TweaksConfig settings
        useDrmSessionForClearPeriods = true,
    ),
)
val bitmovinPlayer = Player.create(context, playerConfig)

// When using Flower Player
val player = FlowerBitmovinPlayer(bitmovinPlayer, context)
```

## References

*   Bitmovin Player: [TweaksConfig.useDrmSessionForClearPeriods](https://cdn.bitmovin.com/player/android/3/docs/player-core/com.bitmovin.player.api/-tweaks-config/use-drm-session-for-clear-periods.html)
*   Media3: [DefaultDrmSessionManager.Builder.setUseDrmSessionsForClearContent](https://developer.android.com/reference/androidx/media3/exoplayer/drm/DefaultDrmSessionManager.Builder#setUseDrmSessionsForClearContent(int...))
