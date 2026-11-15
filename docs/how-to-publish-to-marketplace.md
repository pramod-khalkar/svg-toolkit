# Publishing SVG Toolkit to JetBrains Marketplace

This guide covers preparing a release, uploading the first plugin version, and
publishing later updates. SVG Toolkit is already listed on Marketplace, so most
releases can be uploaded as updates.

## 1. Prepare the release

1. Choose a new version that has not already been uploaded. Marketplace does
   not accept a second artifact with the same plugin version.
2. Update the version in `build.gradle.kts` and synchronize release notes in
   `CHANGELOG.md`, `README.md`, and `patchPluginXml.changeNotes`. Keep the IDE
   compatibility range in `build.gradle.kts` aligned with the versions you
   intend to support; the plugin ID is `com.plugin.svg-icon-preview`.
3. Run the tests, build, and Plugin Verifier:

   ```bash
   ./gradlew test
   ./gradlew build
   ./gradlew verifyPlugin
   ```

   Review the verifier report under `build/reports/pluginVerifier/`. Address
   compatibility errors and review any warnings about the declared build range.
4. Build the distributable ZIP:

   ```bash
   ./gradlew buildPlugin
   ```

   The ZIP is written to `build/distributions/`. For example, version 1.4.0
   produced `build/distributions/svg-toolkit-1.4.0.zip`.
5. Install that ZIP into a clean sandbox or target IDE using **Settings →
   Plugins → ⚙ → Install Plugin from Disk**. Exercise the release-critical
   features before uploading.

## 2. Upload the first version

The first publication must be uploaded manually:

1. Sign in to [JetBrains Marketplace](https://plugins.jetbrains.com/author/me)
   with the JetBrains account that will own the listing.
2. Choose **Add new plugin**, upload the built ZIP, and complete the listing
   details, including the plugin description, category, tags, license, and
   screenshots.
3. Review the compatibility and release information, then submit the listing
   for Marketplace review.

After the listing is created, later releases are uploaded from that plugin's
Marketplace page rather than through **Add new plugin**.

## 3. Upload a later version manually

1. Build and locally test the new version as described above.
2. Open the plugin's Marketplace page and choose **Upload Update**.
3. Select the ZIP from `build/distributions/`. Choose the default **Stable**
   channel for a public release, or choose another channel or hide the update
   if it should not be publicly visible yet.
4. Submit the update and monitor its review status in Marketplace. Approval
   may take time before the update appears to IDE users.

## 4. Optional: publish updates with Gradle

Gradle publishing is available after the plugin has been uploaded to
Marketplace at least once. Add a token provider to the existing
`intellijPlatform` configuration in `build.gradle.kts`:

```kotlin
intellijPlatform {
    publishing {
        token = providers.gradleProperty("intellijPlatformPublishingToken")
    }
}
```

Create a Marketplace personal access token from the
[Marketplace tokens page](https://plugins.jetbrains.com/author/me/tokens), then
provide it to Gradle as the `intellijPlatformPublishingToken` project property.
For example, Gradle maps the environment variable
`ORG_GRADLE_PROJECT_intellijPlatformPublishingToken` to that property. Keep the
token in a secure environment variable, IDE run configuration, or CI secret;
never commit it to the repository or place it in a shared build file.

After setting the token securely, publish the already-tested version with:

```bash
./gradlew publishPlugin
```

The task signs the plugin automatically only when signing credentials are
configured. Follow the [JetBrains plugin-signing
guide](https://plugins.jetbrains.com/docs/intellij/plugin-signing.html) to
configure signing; never commit private keys or passwords.

## Official references

- [Publishing a plugin](https://plugins.jetbrains.com/docs/intellij/publishing-plugin.html)
- [Uploading plugin updates](https://plugins.jetbrains.com/docs/marketplace/plugin-updates.html)
- [Plugin signing](https://plugins.jetbrains.com/docs/intellij/plugin-signing.html)
- [Verifying plugin compatibility](https://plugins.jetbrains.com/docs/intellij/verifying-plugin-compatibility.html)
