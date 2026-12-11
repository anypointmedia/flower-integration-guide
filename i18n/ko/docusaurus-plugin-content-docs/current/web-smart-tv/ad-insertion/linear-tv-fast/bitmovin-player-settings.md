---
sidebar_position: 3
---

# Bitmovin Player 설정

스마트 TV(Samsung Tizen, LG webOS)에서 Bitmovin Player로 DASH Linear 채널을 재생하면, Linear Ad Break의 시작·종료 시점(채널과 광고가 전환되는 시점)에 블랙 스크린이 나타날 수 있습니다.

두 설정을 함께 적용하려면 Bitmovin Player Web 8.215.0 이상이 필요합니다.

이를 막으려면 아래 두 설정을 모두 적용합니다. 기존 `tweaks`와 `options` 값은 그대로 유지합니다.

1. 플레이어 설정에서 `tweaks.dash_clear_buffers_on_period_switches`를 `false`로 설정합니다.
2. `player.load()`에 전달하는 소스의 `options`에 `shouldRecreateSourceBuffersOnPeriodSwitch` 콜백을 추가합니다. 이 콜백은 Flower 광고 Period로 들어가거나 Flower 광고 Period에서 나올 때 `false`를 반환하고, 그 밖의 경우에는 `suggestion`을 반환합니다. Flower 광고 Period의 ID는 `ad-`로 시작합니다.

:::caution 두 설정을 함께 적용하세요
콜백만 추가하면 채널 재생 중에도 Period가 바뀔 때마다 블랙 스크린이 나타날 수 있습니다.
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

`changeChannelUrl()`이 반환한 URL을 로드하는 모든 `player.load()` 호출에 이 `options`를 추가합니다. 프리롤 이후의 로드와 `onError()` 이후 재시작 시의 로드도 포함됩니다.

## 참고 문서

*   Bitmovin Player: [TweaksConfig.dash_clear_buffers_on_period_switches](https://cdn.bitmovin.com/player/web/8/docs/interfaces/Core.TweaksConfig.html)
*   Bitmovin Player: [SourceConfigOptions.shouldRecreateSourceBuffersOnPeriodSwitch](https://cdn.bitmovin.com/player/web/8/docs/interfaces/Core.SourceConfigOptions.html)
