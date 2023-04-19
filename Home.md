# Instructions
Assuming:
1. domain name = `com.mitch`
2. app name = `Todo`

## What to edit
- in [settings.gradle.kts](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/settings.gradle.kts):
  ```gradle.kts
    // BEFORE
    rootProject.name = "appname"
    
    // AFTER
    rootProject.name = "todo"
  ```

- package name from `com.mitch.appname` to `com.mitch.todo` [see how](https://stackoverflow.com/a/29092698/15696479)

- in [app build.gradle.kts](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/build.gradle.kts):
  ```kotlin
    // BEFORE
    val packageName = "com.mitch.appname"

    // AFTER
    val packageName = "com.mitch.todo"
  ```

- in [user_preferences.proto](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/proto/user_preferences.proto):
  ```proto
    // BEFORE
    option java_package = "com.mitch.appname";
    
    // AFTER
    option java_package = "com.mitch.todo";
  ```

- rename [AppName.kt](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/AppName.kt) to `TodoApplication.kt` and its class:
  ```kotlin
    // BEFORE
    class AppName : Application()

    // AFTER
    class TodoApplication : Application()
  ```
- in [AndroidManifest.xml](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/AndroidManifest.xml):
  ```xml
    <!-- BEFORE -->
    android:name=".AppName"
    
    <!-- AFTER -->
    android:name=".TodoApplication"
  ```

- in [Theme.kt](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/ui/theme/Theme.kt):
  ```kotlin
    // BEFORE
    fun AppTheme()
    
    // AFTER
    fun TodoTheme()
  ```
- rename [AppLanguage.kt](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/util/AppLanguage.kt) to `TodoLanguage.kt` and its sealed class:
  ```kotlin
    // BEFORE
    sealed class AppLanguage()
    
    // AFTER
    sealed class TodoLanguage()
  ```

- rename [AppTheme.kt](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/util/AppTheme.kt) to `TodoTheme.kt` and its sealed class:
  ```kotlin
    // BEFORE
    sealed class AppTheme()
    
    // AFTER
    sealed class TodoTheme()
  ```

- in [strings.xml](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/res/values/strings.xml):
  ```xml
    <!-- BEFORE -->
    <string name="app_name">template</string>
    
    <!-- AFTER -->
    <string name="app_name">Todo</string>
  ```
  > :warning: do this for every strings.xml file (i.e. for every app supported language)

- app supported languages in:
  - [locales_config.xml](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/res/xml/locales_config.xml):

  - [build.gradle.kts](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/build.gradle.kts)
    - change the language tags in `resourceConfigurations.addAll(listOf("en", "it"))`
  
  - [AppLanguage.kt](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/util/AppLanguage.kt)
  
  > :warning: all the language tags should match in the 3 points above
  
  > :warning: you must also create the `res/values-*language tag*` folder containing the `strings.xml` file for each language
  
  > :100: [here](https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-13.0.0_r41/core/res/res/values/locale_config.xml) is a list of all the supported language tags as of Android 13

- rename [AppDatabase.kt](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/data/local/db/AppDatabase.kt) to `TodoDatabase.kt` and its abstract class:
  ```kotlin
    // BEFORE
    abstract class AppDatabase : RoomDatabase() {
    }
    
    // AFTER
    abstract class TodoDatabase : RoomDatabase() {
    }
  ```

- in [DatabaseModule.kt](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/di/DatabaseModule.kt):
  ```kotlin
    // BEFORE
    fun providesAppDatabase(@ApplicationContext appContext: Context): AppDatabase {
        return Room.databaseBuilder(
            appContext,
            AppDatabase::class.java,
            "appname.db"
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

- to change formatting rules, edit [detekt.yml](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/config/detekt/detekt.yml)

- to change versions, dependencies and plugins, edit [this file](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/gradle/libs.versions.toml)

## Next steps
- `Make Project` to generate all the files needed to run the app
- in [build.gradle.kts](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/build.gradle.kts) remove `ignoreFailures = true` and fix the errors
- run the app and you should see the Splashscreen followed by the blank [HomeScreen](https://github.com/seve-andre/android-jetpack-compose-template/blob/main/app/src/main/kotlin/com/mitch/appname/ui/HomeScreen.kt)