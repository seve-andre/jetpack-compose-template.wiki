# Instructions
Assuming:
1. domain name = `com.mitch`
2. app name = `Todo`

## What to edit
- in [settings.gradle.kts](https://github.com/seve-andre/jetpack-compose-template/blob/main/settings.gradle.kts):
  ```gradle.kts
    // BEFORE
    rootProject.name = "template"
    
    // AFTER
    rootProject.name = "todo"
  ```

- package name from `com.mitch.template` to `com.mitch.todo` [see how](https://stackoverflow.com/a/29092698/15696479)

- in [app build.gradle.kts](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/build.gradle.kts):
  ```kotlin
    // BEFORE
    val packageName = "com.mitch.template"
    enum class TemplateBuildType
    enum class TemplateFlavorDimension
    enum class TemplateFlavor(val dimension: TemplateFlavorDimension...

    // AFTER
    val packageName = "com.mitch.todo"
    enum class TodoBuildType
    enum class TodoFlavorDimension
    enum class TodoFlavor(val dimension: TodoFlavorDimension...
  ```

- rename [TemplateApplication.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/TemplateApplication.kt) to `TodoApplication.kt` and its class:
  ```kotlin
    // BEFORE
    class TemplateApplication : Application()

    // AFTER
    class TodoApplication : Application()
  ```

- in [AndroidManifest.xml](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/AndroidManifest.xml):
  ```xml
    <!-- BEFORE -->
    android:name=".TemplateApplication"
    
    <!-- AFTER -->
    android:name=".TodoApplication"
  ```

- rename [TemplateAppState.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/TemplateAppState.kt) and its function and class:
  ```kotlin
    // BEFORE
    fun rememberTemplateAppState()
    
    // AFTER
    fun rememberTodoAppState()

    // BEFORE
    class TemplateAppState()

    // AFTER
    class TodoAppState()
  ```

- rename [TemplateTheme.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/designsystem/TemplateTheme.kt) to `TodoTheme.kt` and its function and design system helper:
  ```kotlin
    // BEFORE
    typealias TemplateDesignSystem = MaterialTheme
    fun TemplateTheme()
    
    // AFTER
    typealias TodoDesignSystem = MaterialTheme
    fun TodoTheme()
  ```
> [!WARNING]
> use `TodoDesignSystem` everywhere instead of MaterialTheme and apply the next steps to enforce this pattern.

- rename [TemplateIcons.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/designsystem/TemplateIcons.kt) to `TodoIcons.kt` and its object:
  ```kotlin
    // BEFORE
    object TemplateIcons

    // AFTER
    object TodoIcons
  ```

- rename [TemplateDestination.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/navigation/TemplateDestination.kt) to `TodoDestination.kt` and its sealed interface:
  ```kotlin
    // BEFORE
    sealed interface TemplateDestination

    // AFTER
    sealed interface TodoDestination
  ```

- rename [TemplateNavHost.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/navigation/TemplateNavHost.kt) to `TodoNavHost.kt` and its @Composable:
  ```kotlin
    // BEFORE
    @Composable
    fun TemplateNavHost

    // AFTER
    @Composable
    fun TodoNavHost
  ```

- in [user_preferences.proto](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/proto/com/mitch/template/data/userprefs/user_preferences.proto):
  ```kotlin
    // BEFORE
    option java_package = "com.mitch.template.data.userprefs";
    ...
    TemplateThemePreferenceProto theme = 1;
    enum TemplateThemePreferenceProto ...

    // AFTER
    option java_package = "com.mitch.todo.data.userprefs";
    ...
    TodoThemePreferenceProto theme = 1;
    enum TodoThemePreferenceProto ...
  ```

- rename [TemplateLanguagePreference.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/domain/models/TemplateLanguagePreference.kt) to `TodoLanguagePreference.kt` and its enum class:
  ```kotlin
    // BEFORE
    enum class TemplateLanguagePreference
    
    // AFTER
    enum class TodoLanguagePreference
  ```

- rename [TemplateThemePreference.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/domain/models/TemplateThemePreference.kt) to `TodoThemePreference.kt` and its enum class:
  ```kotlin
    // BEFORE
    enum class TemplateThemePreference
    
    // AFTER
    enum class TodoThemePreference
  ```

- rename [TemplateUserPreferences.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/domain/models/TemplateUserPreferences.kt) to `TemplateUserPreferences.kt` and its data class:
  ```kotlin
    // BEFORE
    data class TemplateUserPreferences
    
    // AFTER
    data class TemplateUserPreferences
  ```

- in [strings.xml](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/res/values/strings.xml):
  ```xml
    <!-- BEFORE -->
    <string name="app_name">Template</string>
    
    <!-- AFTER -->
    <string name="app_name">Todo</string>
  ```
  > ⚠️ do this for every strings.xml file (i.e. for each app-supported language and build type)

- app supported languages in:
  - [TemplateLanguagePreference.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/domain/models/TemplateLanguagePreference.kt)
  
  > ⚠️ you must also create the `res/values-*language tag*` folder containing the `strings.xml` file for each language
  
  > :100: [here](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/res/res/values/locale_config.xml) is a list of all the supported language tags

- in [themes.xml](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/res/values/themes.xml) rename:
  - `NightAdjusted.Theme.Template` ➡️ `NightAdjusted.Theme.Todo`
  - `Theme.Template` ➡️ `Theme.Todo`
  - `Theme.Template.Splash` ➡️ `Theme.Todo.Splash`

- rename [TemplateDatabase.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/data/TemplateDatabase.kt) to `TodoDatabase.kt` and its abstract class:
  ```kotlin
    // BEFORE
    abstract class TemplateDatabase : RoomDatabase() {
    }
    
    // AFTER
    abstract class TodoDatabase : RoomDatabase() {
    }
  ```

- in [DefaultDependenciesProvider.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/di/DefaultDependenciesProvider.kt):
  ```kotlin
    // BEFORE
    override val database: TemplateDatabase by lazy {
        Room.databaseBuilder(
            context,
            TemplateDatabase::class.java,
            "template.db"
        ).build()
    }
    
    // AFTER
    override val database: TodoDatabase by lazy {
        Room.databaseBuilder(
            context,
            TodoDatabase::class.java,
            "todo.db"
        ).build()
    }
  
  ```

- update all references of "template/Template" inside [ui/designsystem/components/snackbars](https://github.com/seve-andre/jetpack-compose-template/tree/main/app/src/main/kotlin/com/mitch/template/ui/designsystem/components/snackbars) to "todo/Todo"

- to change formatting rules, edit [detekt.yml](https://github.com/seve-andre/jetpack-compose-template/blob/main/config/detekt/detekt.yml)

- to change versions, dependencies and plugins, edit [this file](https://github.com/seve-andre/jetpack-compose-template/blob/main/gradle/libs.versions.toml)

## Lint
- in [build.gradle.kts](https://github.com/seve-andre/jetpack-compose-template/blob/main/lint/build.gradle.kts), change the `Lint-Registry-v2` attribute:
  ```kotlin
  // BEFORE
  attributes["Lint-Registry-v2"] = "com.mitch.template.lint.TemplateIssueRegistry"

  // AFTER
  attributes["Lint-Registry-v2"] = "com.mitch.todo.lint.TodoIssueRegistry"
  ```

- rename [TemplateIssueRegistry](https://github.com/seve-andre/jetpack-compose-template/blob/main/lint/src/main/kotlin/com/mitch/template/lint/TemplateIssueRegistry.kt) to `TodoIssueRegistry.kt` and update vendor info.

- in [com.android.tools.lint.client.api.IssueRegistry](https://github.com/seve-andre/jetpack-compose-template/blob/main/lint/src/main/resources/META-INF/services/com.android.tools.lint.client.api.IssueRegistry) update issue registry package.
  ```
  // BEFORE
  com.mitch.template.lint.TemplateIssueRegistry

  // AFTER
  com.mitch.todo.lint.TodoIssueRegistry
  ```

- in [DesignSystemDetector](https://github.com/seve-andre/jetpack-compose-template/blob/main/lint/src/main/kotlin/com/mitch/template/lint/compose/designsystem/DesignSystemDetector.kt) update replaces:
  ```kotlin
  // BEFORE
  Reportable(
      wrongName = "MaterialTheme",
      correctName = "TemplateTheme",
      fix = Fix(fileExceptions = listOf(FileName.of("TemplateTheme"))) {
          it.replace()
              .text("MaterialTheme")
              .with("com.mitch.template.ui.designsystem.TemplateTheme")
              .shortenNames()
              .build()
      }
  )

  Reportable(
      wrongName = "Icons",
      correctName = "TemplateIcons",
      fix = Fix(fileExceptions = listOf(FileName.of("TemplateIcons"))) {
          it.replace()
              .text("Icons")
              .with("com.mitch.template.ui.designsystem.TemplateIcons")
              .shortenNames()
              .build()
      }
  )

  Reportable(
      wrongName = "MaterialTheme",
      correctName = "TemplateDesignSystem",
      fix = Fix(fileExceptions = listOf(FileName.of("TemplateTheme"))) {
          it.replace()
              .text("MaterialTheme")
              .with("com.mitch.template.ui.designsystem.TemplateDesignSystem")
              .shortenNames()
              .build()
      }
  )

  // AFTER
  Reportable(
      wrongName = "MaterialTheme",
      correctName = "TodoTheme",
      fix = Fix(fileExceptions = listOf(FileName.of("TodoTheme"))) {
          it.replace()
              .text("MaterialTheme")
              .with("com.mitch.todo.ui.designsystem.TodoTheme")
              .shortenNames()
              .build()
      }
  )

  Reportable(
      wrongName = "Icons",
      correctName = "TodoIcons",
      fix = Fix(fileExceptions = listOf(FileName.of("TodoIcons"))) {
          it.replace()
              .text("Icons")
              .with("com.mitch.todo.ui.designsystem.TodoIcons")
              .shortenNames()
              .build()
      }
  )

  Reportable(
      wrongName = "MaterialTheme",
      correctName = "TodoDesignSystem",
      fix = Fix(fileExceptions = listOf(FileName.of("TodoTheme"))) {
          it.replace()
              .text("MaterialTheme")
              .with("com.mitch.todo.ui.designsystem.TodoDesignSystem")
              .shortenNames()
              .build()
      }
  )
  ```

## Next steps
- delete the old `build` folders inside all modules
- `Make Project` to generate all the files needed to run the app
- run the app and you should see the Splashscreen followed by the [HomeScreen](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/screens/home/HomeScreen.kt)