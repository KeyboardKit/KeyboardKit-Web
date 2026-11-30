---
title:  KeyboardKit is now available for Android
date:   2026-11-30 06:00:00 +0100
tags:   android

assets: /assets/blog/26/1130/
image: /assets/blog/26/1130/image.jpg
image-show: 0

langlot: https://langlotresearch.com
---

KeyboardKit for Android is now available as a public alpha preview! 🤖 This is a fully native Kotlin & Jetpack Compose port of KeyboardKit, with full feature parity with the iOS SDK.

![KeyboardKit for Android]({{page.image}})


## Tech

KeyboardKit for Android is not a cross-platform wrapper or a bridge to iOS code. It's a fully native port, written in Kotlin and Jetpack Compose, which means that it looks, feels, and behaves like an Android keyboard should.

Android developers can use the tools, languages, and patterns they already know, and use the same concepts as on iOS, which makes it easy for teams to build keyboards for both platforms.


## Features

The Android SDK has full feature parity with iOS, which means that it has all the features that you know from KeyboardKit for iOS.

This includes [localized keyboards](/languages) in all languages, as well as [actions](/features/actions), [layouts](/features/layout), [callouts](/features/callouts), [feedback](/features/feedback), [styling](/features/styling), [themes](/features/themes), [emojis](/features/emojis), [fonts](/features/fonts), [GIFs](/features/gifs), [clipboard](/features/clipboard), [dictation](/features/dictation), [text input fields](/features/text-input), [settings](/features/settings), and much more.

Features that don't make sense on Android are omitted, like how iOS can detect and act on external keyboards.


## Autocomplete

The Android SDK also has full support for [autocomplete](/features/autocomplete), but it's currently limited to the user's local dictionary, which provides limited corrections.

Full autocomplete will be rolled out later in December, with the [Langlot]({{page.langlot}}) engine from Langlot Research. This will provide high-quality, on-device suggestions and predictions.


## Future Work

While the Android SDK is feature complete, there's still work left to do before the full release. For instance, the SDK needs thorough testing, which we will do throughout December.

Some form factors, like tablets, will also need more work, to make sure that the keyboard looks and behaves as it should on larger screens, and we look forward to act on feedback from our early testers.

We will also aim to publish an online documentation later in December. Until then, there's a getting started guide to get you going, after which most APIs are very similar to the iOS SDK.


## Getting Access

The alpha release is currently available to [business customers](/business), while we work on finalizing the full release and trying it out on various devices.

If you're a business customer and want access to the Android alpha, [reach out]({{site.urls.email}}) to get free access to the SDK for a limited time. You can find release notes and more information in the [KeyboardKit Android]({{site.urls.github-android}}) repository.


## Conclusion

We are very excited to finally bring KeyboardKit to Android! We'll share more information as we get closer to the full release.
