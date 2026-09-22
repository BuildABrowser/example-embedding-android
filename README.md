# BuildABrowser Android Embedding Example

### Please make sure you use the `noAssertions` build variant - you will get a white screen if using `debug`!

The Android Embedding Layer for BuildABrowser allows you to embed a pre-configured instance of the
BuildABrowser renderer into your Jetpack Compose for Android application. It is intended for
Android Desktop, as BuildABrowser is not designed for mobile devices.

This API may change in future releases.

---

BuildABrowser's Android Embedding Layer requires a number of changes to your gradle file:
* Add JitPack to your repositories block (`maven { url 'https://jitpack.io/' }`)
* Add the dependency to your repositories block (`implementation(libs.bab.embedding.android)`)
* Set your SDK version to 37.1
* Add a build variant to disable assertions (the embedding layer currently does not run with assertions enabled)
* Add a rule to deduplicate license files

You can view `app/build.gradle` in this repository for a reference on how to do all of this.

You must also add the dependency to your libs.versions.toml
In libraries, `bab-embedding-android = { module = "com.github.BuildABrowser.BuildABrowser-Android:EmbeddingAndroid", version.ref = "babEmbeddingAndroid" }`
In versions, `babEmbeddingAndroid = "0.1.0"`

Add the embedding layer to your dependencies block:

Fetching the dependency from JitPack can take a hot second. If Gradle times out, retry a few times.

Once you've configured Gradle, you can use this example:

```kotlin
@Composable
fun App(modifier: Modifier = Modifier) {
    EmbedFrame(
        url = "https://buildabrowser.net/",
        modifier = modifier
    )
}
```

Point your activity to use your new composable.

---

If you need access to the underlying `RenderingEngineBuilder` or need to re-use the `RenderingEngine` instance across multiple frames, substitute `EmbedFrame` with it's method body.

```kotlin
@Composable
fun EmbedFrame(
    url: String,
    modifier: Modifier
) {
    val context = LocalContext.current
    val frame = remember {
        // AndroidEmbedding.createRenderingEngine(context), inlined in this README for your convenience.
        val builder = RenderingEngineBuilder.create()
        configure(builder, context)
        val renderingEngine = builder.build()

        val frame = renderingEngine.createFrame()
        frame.navigate(URI(url))
        frame
    }

    DisposableEffect(Unit) { onDispose { frame.close() } }

    val frameGUI = FrameGUI(frame)
    return frameGUI.FrameComponent(modifier)
}
```

Use your IDE's code navigation features to find the methods that the builder provides.

Documentation for the builder's set methods can be found in the builder's interface file (as JavaDoc comments) or at the bottom of the README for the
[Swing Embedding Layer](https://github.com/BuildABrowser/example-embedding-swing/blob/main/README.md). Configured defaults will differ from those
listed in the Swing Embedding Layer's README.

You can only have one active `FrameGUI` per frame. Attempting to have multiple active `FrameGUI`s mapped to the same frame will lead to undefined behaviour.
