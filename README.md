# Enliq Story for Android

Image and video stories for Jetpack Compose apps, by Enliq.

The latest version is **1.1.0**. It needs Android 7.0 (API 24) or newer.

## Install

The SDK is served from this repository's Maven repository, with no token. Add it next to your other repositories:

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        exclusiveContent {
            forRepository { maven("https://loodos.github.io/enliq-story-android-sdk") }
            filter { includeModule("com.loodos.enliq", "storysdk") }
        }
    }
}
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.loodos.enliq:storysdk:1.1.0")
}
```

The SDK's composables take an `ImmutableList`, so the app also depends on `org.jetbrains.kotlinx:kotlinx-collections-immutable`.

## Show stories

`StoryListComponent` shows the row of story circles and, when one is tapped, the stories full screen:

```kotlin
StoryListComponent(
    isShowSnaps = false,
    storyList = stories.toImmutableList(),
    onSnapViewed = { storyId, snapId -> /* the snap was shown */ },
    onSnapOpened = { snapId -> /* a snap opened */ },
    onRedirect = { url, snapId -> /* the snap's link was tapped */ },
    onDismiss = { /* the stories were closed */ },
)
```

`isShowSnaps = true` opens the stories at `initialIndex` right away.

A story is a `StoryDomainModel` with its `SnapDomainModel`s, the images and videos it shows. A snap's `mediaType` is `Constants.VIDEO` for a video. Its optional `LinkDomainModel` shows a button (`StoryButtonType.Button`) or a swipe-up text (`StoryButtonType.Text`); tapping it calls `onRedirect`.

## Your own story pager

To lay out the full-screen stories yourself, show one story with `StoryContent` on each page of a `HorizontalPager`:

```kotlin
HorizontalPager(state = pagerState) { page ->
    val story = stories[page]
    StoryContent(
        storyContainer = story,
        storyProgressState = rememberStoryProgressState(totalStep = story.snaps.size),
        isSnapFullVisible = !pagerState.isScrollInProgress && pagerState.offsetForPage(page) == 0f,
        onSnapViewed = { storyId, snapId -> },
        onRedirect = { url, snapId -> },
        onNextStory = { /* scroll to page + 1 */ },
        onPreviousStory = { /* scroll to page - 1 */ },
        onCloseClick = { },
        modifier = Modifier.storyContentPagerTransforms(pagerState = pagerState, page = page),
    )
}
```

## Releases

See this repository's [releases](../../releases) for each version.
