<details>
  <summary><strong>Hide keys from version control (Git)</strong></summary>
  <p>
  The <a href="https://github.com/google/secrets-gradle-plugin">secrets-gradle-plugin</a> is used to hide API keys, urls, etc. from version control. It lets you access these keys inside:
  <ul>
    <li>kotlin: using <strong>BuildConfig</strong>, like BuildConfig.myKey</li>
    <li>AndroidManifest.xml: with this syntax <strong>${myKey}</strong> (⚠️ keys inside manifest are still visible when decompiling the apk, so make sure to apply restrictions to those APIs)
  </ul>

  You can also create buildtype-based or flavor based properties files, like `debug.properties` for a debug variant.
</p>
</details>

<details>
  <summary><strong>Encrypted DataStore</strong></summary>

  1. Copy [KeyStoreManager.kt](https://github.com/seve-andre/android-utils/blob/main/app/src/main/kotlin/com/mitch/androidutils/utils/keystore/KeyStoreManager.kt)
  2. Change the DataStore serializer, like this:
    
  ```kotlin
  class UserPreferencesSerializer @Inject constructor(
      @Dispatcher(Io) private val ioDispatcher: CoroutineDispatcher,
      private val keyStoreManager: KeyStoreManager = KeyStoreManager("user_preferences")
  ) : Serializer<UserPreferences> {
      override val defaultValue: UserPreferences = UserPreferences()

      override suspend fun readFrom(input: InputStream): UserPreferences {
          // 1st change
          val decryptedBytes = keyStoreManager.decrypt(input)
          
          return try {
              withContext(ioDispatcher) {
                  ProtoBuf.decodeFromByteArray<UserPreferences>(bytes = decryptedBytes)
              }
          } catch (exception: SerializationException) {
              throw CorruptionException("Cannot read proto. $exception")
          }
      }

      override suspend fun writeTo(t: UserPreferences, output: OutputStream) {
          withContext(ioDispatcher) {
              // 2nd change
              keyStoreManager.encrypt(
                  bytes = ProtoBuf.encodeToByteArray(t),
                  outputStream = output
              )
          }
      }
  }
  ```

</details>

<details>
  <summary><strong>Navigation arguments</strong></summary>
  <p>
  Since compose navigation v2.8.0, <a href="https://developer.android.com/guide/navigation/design/type-safety">typesafe navigation</a> has been implemented. To retrieve navigation arguments, there are 2 possibilities:
    <ul>
      <li><strong>backstackEntry.toRoute()</strong> like in <a href="https://developer.android.com/guide/navigation/design/type-safety#graph">this example</a></li>
     <li><strong>savedStateHandle.toRoute()</strong> inside a ViewModel</li>
    </ul>
  </p>
</details>

<details>
  <summary><strong>Get Activity inside @Composable</strong></summary>
  
  ```kotlin
  @Composable
  fun MyScreen() {
      val context = LocalContext.current
      val activity = context.findActivity()
  }

  private tailrec fun Context.findActivity(): Activity? {
      return when (this) {
          is Activity -> this
          is ContextWrapper -> this.baseContext.findActivity()
          else -> null
      }
  }
  ```
</details>

<details>
  <summary><strong>Get app info</strong></summary>
  
  ```kotlin
  @Composable
  fun MyScreen() {
      val context = LocalContext.current
      val appVersion = context.getAppVersion()
  }

  data class AppVersion(
      /**
       * App string version e.g. 1.0.0, 1.1.0, ...
       */
      val versionName: String,

      /**
       * App code version e.g. 1, 2, 3, ...
       */
      val versionCode: Long
  )

  fun Context.getAppVersion(): AppVersion? {
      return try {
          val packageManager = this.packageManager
          val packageInfo = packageManager.getPackageInfoCompat(this.packageName)
          AppVersion(
              versionName = packageInfo.versionName,
              versionCode = PackageInfoCompat.getLongVersionCode(packageInfo)
          )
      } catch (e: PackageManager.NameNotFoundException) {
          // Timber.e(e)
          null
      }
  }

  private fun PackageManager.getPackageInfoCompat(packageName: String): PackageInfo {
      return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
          this.getPackageInfo(packageName, PackageManager.PackageInfoFlags.of(0))
      } else {
          this.getPackageInfo(packageName, 0)
      }
  }
  ```
</details>

<details>
  <summary><strong>Open email app</strong></summary>

  ```kotlin
  @Composable
  fun MyScreen() {
      val context = LocalContext.current
      val onSendEmail = { context.sendEmail(Email(to = listOf(EmailAddress("example@gmail.com")))) }
  }

  fun Context.sendEmail(email: Email) {
      val actionSendType = when {
          email.attachments.isEmpty() -> Intent.ACTION_SENDTO
          email.attachments.size == 1 -> Intent.ACTION_SEND
          else -> Intent.ACTION_SEND_MULTIPLE
      }

      val intent = Intent(actionSendType).apply {
          data = Uri.parse("mailto:") // Only email apps handle this.

          // to
          putExtra(Intent.EXTRA_EMAIL, email.to.map { it.value }.toTypedArray())

          // cc
          if (email.cc.isNotEmpty()) {
              putExtra(Intent.EXTRA_CC, email.cc.map { it.value }.toTypedArray())
          }

          // bcc
          if (email.bcc.isNotEmpty()) {
              putExtra(Intent.EXTRA_BCC, email.cc.map { it.value }.toTypedArray())
          }

          // subject
          email.subject?.let {
              putExtra(Intent.EXTRA_SUBJECT, it)
          }

          // body
          email.body?.let {
              putExtra(Intent.EXTRA_TEXT, it)
          }

          // attachments
          if (email.attachments.isNotEmpty()) {
              putExtra(Intent.EXTRA_STREAM, email.attachments.toTypedArray())
          }
      }
      if (intent.resolveActivity(this.packageManager) != null) {
          startActivity(intent)
      }
  }

  data class Email(
      val to: List<EmailAddress>,
      val cc: List<EmailAddress> = emptyList(),
      val bcc: List<EmailAddress> = emptyList(),
      val subject: String? = null,
      val body: String? = null,
      val attachments: List<Uri> = emptyList()
  )

  @JvmInline
  value class EmailAddress(val value: String)
  ```
</details>

<details>
  <summary><strong>Get app locale from @Composable</strong></summary>

  ```kotlin
  @Composable
  fun MyScreen() {
      val context = LocalContext.current
      val locale = getLocale()
  }

  @Composable
  @ReadOnlyComposable
  fun getLocale(): Locale {
      val configuration = LocalConfiguration.current
      return ConfigurationCompat.getLocales(configuration).get(0)
          ?: LocaleListCompat.getDefault()[0]!!
  }
  ```
</details>

<details>
  <summary><strong>Open PlayStore app</strong></summary>
  <p>Get util functions from <a href="https://github.com/seve-andre/android-utils/blob/main/app/src/main/kotlin/com/mitch/androidutils/utils/playstore/PlayStore.kt">this link<a/> (omitted for brevity)</p>
</details>

<details>
  <summary><strong>Open PlayStore app</strong></summary>
</details>

For more complicated features, see [here](https://github.com/seve-andre/jetpack-compose-template?tab=readme-ov-file#useful-features) or take a look at other util functions [here](https://github.com/seve-andre/android-utils/tree/main)