# Instructions
Assuming:
1. domain name = `com.mitch`
2. app name = `Todo`

## What to edit
- in the same directory as `settings.gradle.kts`, create a file named **`secrets.properties`**. This file is intended to store private keys, allowing you to use them in your code without committing them to version control. For more information, refer to https://github.com/google/secrets-gradle-plugin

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
    enum class TemplateFlavorDimension
    enum class TemplateFlavor(val dimension: TemplateFlavorDimension...

    // AFTER
    val packageName = "com.mitch.todo"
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

- in [detekt.yml](https://github.com/seve-andre/jetpack-compose-template/blob/main/config/detekt/detekt.yml), search for `ForbiddenImport` and do the following to forbid MaterialTheme import in all files, except one:
  ```kotlin
    // BEFORE
    ForbiddenImport:
      active: true
      imports:
        - reason: "Use: com.mitch.template.ui.designsystem.TemplateDesignSystem - not using project-defined Design System helper"
          value: "androidx.compose.material3.MaterialTheme"
      excludes: [ '**/main/kotlin/com/mitch/template/ui/designsystem/TemplateTheme.kt' ]
      forbiddenPatterns: ''

    // AFTER
    ForbiddenImport:
      active: true
      imports:
        - reason: "Use: com.mitch.todo.ui.designsystem.TodoDesignSystem - not using project-defined Design System helper"
          value: "androidx.compose.material3.MaterialTheme"
      excludes: [ '**/main/kotlin/com/mitch/todo/ui/designsystem/TodoTheme.kt' ]
      forbiddenPatterns: ''
  ```

- regenerate the [baseline.xml](https://github.com/seve-andre/jetpack-compose-template/blob/main/config/detekt/baseline.xml) with the `./gradlew detektBaseline` command in terminal and remove the old references to "Template"

- go to `Settings` ➡️ `Appearance & Behavior` ➡️ `Scopes`, click on the ➕ button ➡️ `Local`, name it `Design System scope` and inside pattern put this `!file[todo.app.main]:kotlin/com/mitch/todo/ui/designsystem/TodoTheme.kt` and click `Apply`

- stay in `Settings` and go to `Editor` ➡️ `Inspections`, click on the ➕ button ➡️ `Add Structural Replace Inspection...`:
  - in `Search template` put `MaterialTheme`
  - in `Replace template` put `com.mitch.todo.ui.designsystem.TodoDesignSystem` and tick both `Shorten fully qualified names` and `Reformat`
  - apply `Design system scope` clicking on ➕ button under Scope and select the desired severity level
  - if everything is correct, you shouldn't see any errors inside `TodoTheme.kt`

- rename [TemplateIcons.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/designsystem/TemplateIcons.kt) to `TodoIcons.kt` and its object:
  ```kotlin
    // BEFORE
    object TemplateIcons

    // AFTER
    object TodoIcons
  ```

- rename [TemplateDestinations.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/navigation/TemplateDestinations.kt) to `TodoDestinations.kt` and its object:
  ```kotlin
    // BEFORE
    object TemplateDestinations

    // AFTER
    object TodoDestinations
  ```

- rename [TemplateNavHost.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/navigation/TemplateNavHost.kt) to `TodoNavHost.kt`, its @Composable and the start destination:
  ```kotlin
    // BEFORE
    @Composable
    fun TemplateNavHost

    sealed interface TemplateStartDestination {
        data class Screen(val screen: TemplateNavigation.Screen) : TemplateStartDestination
        data class Graph(val graph: TemplateNavigation.Graph) : TemplateStartDestination
    }

    // AFTER
    @Composable
    fun TodoNavHost

    sealed interface TodoStartDestination {
        data class Screen(val screen: TodoNavigation.Screen) : TodoStartDestination
        data class Graph(val graph: TodoNavigation.Graph) : TodoStartDestination
    }
  ```

- rename [TemplateLanguageConfig.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/domain/models/TemplateLanguageConfig.kt) to `TodoLanguageConfig.kt` and its enum class:
  ```kotlin
    // BEFORE
    enum class TemplateLanguageConfig
    
    // AFTER
    enum class TodoLanguageConfig
  ```

- rename [TemplateThemeConfig.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/domain/models/TemplateThemeConfig.kt) to `TodoThemeConfig.kt` and its enum class:
  ```kotlin
    // BEFORE
    enum class TemplateThemeConfig
    
    // AFTER
    enum class TodoThemeConfig
  ```

- in [strings.xml](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/res/values/strings.xml):
  ```xml
    <!-- BEFORE -->
    <string name="app_name">Template</string>
    
    <!-- AFTER -->
    <string name="app_name">Todo</string>
  ```
  > ⚠️ do this for every strings.xml file (i.e. for every app supported language)

- in [themes.xml](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/res/values/themes.xml) rename:
  - `NightAdjusted.Theme.Template` ➡️ `NightAdjusted.Theme.Todo`
  - `Theme.Template` ➡️ `Theme.Todo`
  - `Theme.Template.Splash` ➡️ `Theme.Todo.Splash`

- app supported languages in:
  - [TemplateLanguageConfig.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/domain/models/TemplateLanguageConfig.kt)
  
  > ⚠️ you must also create the `res/values-*language tag*` folder containing the `strings.xml` file for each language
  
  > :100: [here](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/res/res/values/locale_config.xml) is a list of all the supported language tags

- rename [TemplateDatabase.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/data/TemplateDatabase.kt) to `TodoDatabase.kt` and its abstract class:
  ```kotlin
    // BEFORE
    abstract class TemplateDatabase : RoomDatabase() {
    }
    
    // AFTER
    abstract class TodoDatabase : RoomDatabase() {
    }
  ```

- in [DatabaseModule.kt](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/di/DatabaseModule.kt):
  ```kotlin
    // BEFORE
    fun providesTemplateDatabase(@ApplicationContext appContext: Context): TemplateDatabase {
        return Room.databaseBuilder(
            appContext,
            TemplateDatabase::class.java,
            "template.db"
        ).build()
    }
    
    // AFTER
    fun providesTodoDatabase(@ApplicationContext appContext: Context): TodoDatabase {
        return Room.databaseBuilder(
            appContext,
            TodoDatabase::class.java,
            "todo.db"
        ).build()
    }
  
  ```

- update all references of "template/Template" inside [ui/designsystem/snackbars](https://github.com/seve-andre/jetpack-compose-template/tree/main/app/src/main/kotlin/com/mitch/template/ui/designsystem/components/snackbars) to "todo/Todo"

- to change formatting rules, edit [detekt.yml](https://github.com/seve-andre/jetpack-compose-template/blob/main/config/detekt/detekt.yml)

- to change versions, dependencies and plugins, edit [this file](https://github.com/seve-andre/jetpack-compose-template/blob/main/gradle/libs.versions.toml)

## Next steps
- `Make Project` to generate all the files needed to run the app
- run the app and you should see the Splashscreen followed by the [HomeScreen](https://github.com/seve-andre/jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/template/ui/screens/home/HomeScreen.kt)