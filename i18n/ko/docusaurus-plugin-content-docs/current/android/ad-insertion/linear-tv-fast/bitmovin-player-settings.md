---
sidebar_position: 5
---

# Bitmovin Player 설정

Bitmovin Player로 DRM이 적용된 Linear 채널을 재생하면, Linear Ad Break의 시작·종료 시점(채널과 광고가 전환되는 시점)에 블랙 스크린이 나타날 수 있습니다.

이를 막으려면 Bitmovin Player `TweaksConfig`의 `useDrmSessionForClearPeriods`를 `true`로 설정합니다. `FlowerBitmovinPlayer`를 사용하는 경우와 직접 생성한 Bitmovin Player를 SDK에 전달하는 경우 모두 해당합니다.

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

## 참고 문서

*   Bitmovin Player: [TweaksConfig.useDrmSessionForClearPeriods](https://cdn.bitmovin.com/player/android/3/docs/player-core/com.bitmovin.player.api/-tweaks-config/use-drm-session-for-clear-periods.html)
*   Media3: [DefaultDrmSessionManager.Builder.setUseDrmSessionsForClearContent](https://developer.android.com/reference/androidx/media3/exoplayer/drm/DefaultDrmSessionManager.Builder#setUseDrmSessionsForClearContent(int...))
