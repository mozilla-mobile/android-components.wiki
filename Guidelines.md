**_ - - DRAFT - - _**

# 💚 Kotlin 

We strive to implement all components in [Kotlin](https://kotlinlang.org/) following [Kotlin idioms](https://kotlinlang.org/docs/reference/idioms.html). Java code from existing projects, that gets imported as a new components, will be transformed to Kotlin code eventually.

# ✅ 100% Code coverage

We aim for a code coverage of 100%. Every new line of code should come with a test. Testing should not be an afterthought. The developer writing code is also responsible for proving its correctness with tests. Untestable code should be refactored to be testable.

We prefer stable unit tests and integration tests with the help of Robolectric over (flaky) UI tests required to run on devices.

# ♿ Accessible to all

Apps based on our components should work for all people. We are following the [Accessibility guidelines](https://developer.android.com/guide/topics/ui/accessibility/index.html) when writing user-facing components.

# ✨ Clean Code

We produce well-crafted components and follow best practices and patterns. We are using automated tools to avoid programming errors and enforce a consistent style.

# 🔗 No dependencies

Using a component should not force a framework or transitive dependency on the consumer of the component. We try to keep our components free from dependencies. We consider the [Android Support Libraries](https://developer.android.com/topic/libraries/support-library/index.html) and the [Kotlin Standard Library](https://kotlinlang.org/api/latest/jvm/stdlib/index.html) (including Coroutines) as essential building blocks for a mondern Android application.

# ⚡ Fast and responsive UI

Our user-facing components offer an interactive UI that reponds quickly to user input. We avoid using the UI thread for anything other than interacting with UI widgets. We prefer using light-weight Kotlin Coroutines over custom threading code.

# 🤖 Embrace the platform

We make use of the Android platform's features and try to be a good citizen. We follow the patterns of the Android platform over inventing our own or copying other platforms. We follow the [Material Design guidelines](https://material.io/guidelines/) and only divert from it if we have very compelling arguments.