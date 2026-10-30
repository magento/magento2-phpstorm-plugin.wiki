Keep track of Magento Open Source, Adobe Commerce, and Mage-OS releases and security advisories while you work. The plugin detects your project's edition and installed version and shows release and security updates separately. These checks inform you; they do not install upgrades or apply patches.

## Start checking your project

1. Open **Settings / Preferences** and search for **Magento**.
2. Enable Magento integration and select your Magento project root if needed.
3. Leave **Check for releases and security advisories automatically** enabled to check when you open the project and then every hour.
4. Choose **Published within**: **Month**, **Week**, **2 days**, or **12 hours**. Use a shorter period for frequent checks, or a longer one to catch up after time away. **Month** is the default.
5. Click **Apply**, then **Check Magento updates**. You can also use **Tools → Check Magento Updates** at any time.

The selected period filters **both manual and automatic results**. It does not change the hourly checking schedule. When a publication has only a date, it is included if that date overlaps the selected period in UTC.

Manual checks work even when automatic checks are off. Apply changes to the project root, **Published within**, or feed URL before using the settings button: it uses your saved settings. Normally, leave **Updates feed URL** at `https://magento.watch/api/v1`.

![Magento settings showing automatic checks, Published within, the normal feed, and Check Magento updates](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/assets/notifier-settings-2026.3.5.png)

*Plugin 2026.3.5 in PhpStorm, using the Harbor Store demonstration project and the normal magento.watch feed.*

## Read the results

Release and security notifications begin with the publication age, such as **Published 17 days ago**. This tells you how old the release or advisory is; the **Checked** time tells you when the plugin checked it.

| Result | What it means | What to do |
| --- | --- | --- |
| Release update — information | A newer stable release or patch release was published within your selected period. | Choose **View release details** to review it before planning an upgrade. |
| Security update — error | A recent advisory applies to your version, and the plugin did not find fixes for all of it in your project. A separate security patch can matter even when the version number has not changed. | Choose **View security report** to review the advisory and available fixes. |
| End of support — warning | Your version has passed its published end-of-support date, and that date falls within your selected period. | Review the details and plan a supported upgrade. |

Separate end-of-support warnings are limited by **Published within** too. **No new warning does not prove that your version is still supported.** Check the version's report for its support status.

![Security notification with publication age and available actions](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/assets/notifier-security-2026.3.5.png)

*Real security result from the normal feed for a demonstration project configured as Magento Open Source 2.4.8-p5. Publication age and check time reflect when the screenshot was taken.*

![Release notification with publication age and available actions](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/assets/notifier-release-2026.3.5.png)

*Demonstration using the real plugin and a local demonstration feed: Magento Open Source 2.4.9 is a real release, but its publication date was moved into the selected period to show this card. “Published 1 day ago” is illustrative, not its actual release age. The normal feed had no stable release within the past month when these screenshots were taken. No notification text or controls were edited.*

## Open the full report

The notification actions open **magento.watch**. You can also open a report without a notification or a **View security report** button:

1. Visit [magento.watch](https://magento.watch/).
2. Choose your distribution: **Magento Open Source**, **Adobe Commerce**, or **Mage-OS**.
3. Open your project's exact installed version and review its security and support information.

For example, [Magento Open Source 2.4.8-p5](https://magento.watch/versions/magento-community/2.4.8-p5) has its own report. Match the edition and version shown in your Magento settings or check result. A release notification opens the newer release's page; for your current security status, open your installed version instead.

## Control reminders

- **Snooze for 1 day** suppresses automatic reminders for that finding for a day. A manual check can show it again, and a different finding can still appear automatically.
- **Disable automatic checks** turns off background checks for this project. Manual checks remain available. Turn automatic checks back on in Magento settings.
- Automatic checks do not repeatedly announce unchanged findings.

## After applying a patch or upgrading

The plugin checks installed fixes and recognized local patch configuration, including Composer patches and Cloud patch configuration. If it finds fixes for an advisory, that advisory may no longer trigger a warning. Simply having the Cloud Patches package installed does not mean every relevant fix is applied; the applicable Commerce and B2B fixes matter too.

Run **Check Magento Updates** again after changing patches or upgrading. A resolved security notification is dismissed after a recheck confirms the fixes. **Local patch information describes your project; it does not confirm what is deployed to production.** Verify the production deployment separately.

## When nothing appears, or a check cannot finish

Run **Tools → Check Magento Updates** to see the current result. A failed background check does not necessarily display an error.

| Manual-check result | How to read it |
| --- | --- |
| No newer releases or security advisories within the selected period | Nothing matching that period was found. Older applicable advisories may still exist. Use the full version report for a broader review. |
| Recent advisories covered by installed fixes or local patch configuration | The plugin recognized fixes in this project. Production deployment has not been verified. |
| Security coverage is unknown | There is not enough verified information to assess security. This is not a clean security result. |
| Update information is unavailable | The check could not obtain the information it needs. Follow the message; it may say a retry will happen in two minutes. Check your connection, saved feed URL, and the project's `composer.lock`, then try again. |
| Cached result; refresh failed | The result reuses earlier information. Read **Last successful check** to see its age and try again later for a fresh result. |
| Development version or source checkout; checks skipped | The project is not being checked as an exact installed release. No security conclusion is available from this check. |

If the manual action is unavailable or gives no result, verify that Magento integration is enabled and the project root is correct. A quiet automatic check, an unavailable check, or a cached result is not evidence that the project is secure.

## Related information

- [2026.3.5 release — publication periods and publication age](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.5)
- [2026.3.4 release — release and security notifications](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.4)
- [2026.3.4-p1 release — Cloud Patches recognition](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.4-p1)
- [Release and security information on magento.watch](https://magento.watch/)
