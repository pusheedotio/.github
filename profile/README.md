<p align="center">
  <a href="https://pushee.io"><img src="icon.svg" width="72" height="72" alt="Pushee"></a>
</p>

<h1 align="center">Pushee</h1>

<p align="center">
  <b>Bring your users back to your app.</b><br>
  Push notifications, in-app messages, inbox and SMS for iOS, Android and the web.<br>
  A leaner, cheaper alternative to OneSignal, built and hosted in Germany.
</p>

<p align="center">
  <a href="https://pushee.io">Website</a> ·
  <a href="https://pushee.io/docs">Docs</a> ·
  <a href="https://pushee.io/docs/api-reference">API reference</a> ·
  <a href="https://pushee.io/pricing">Pricing</a> ·
  <a href="https://pushee.io/docs/migrating-from-onesignal">Migrate from OneSignal</a>
</p>

---

## Start here

| You want to… | Go to |
|---|---|
| Add push to an iOS or Android app | [pushee-swift](https://github.com/pusheedotio/pushee-swift) · [pushee-android](https://github.com/pusheedotio/pushee-android) |
| Add push to a cross-platform app | [pushee-flutter](https://github.com/pusheedotio/pushee-flutter) · [pushee-react-native](https://github.com/pusheedotio/pushee-react-native) · [more SDKs](#app-sdks) |
| Send pushes from your backend | [Server SDKs](#server-sdks) or the [REST API](https://pushee.io/docs/rest-api) |
| Work from the terminal | [pushee-cli](https://github.com/pusheedotio/pushee-cli) |
| Let Claude Code set it all up | [pushee-claude-code](https://github.com/pusheedotio/pushee-claude-code) |
| Move over from OneSignal | [Migration guide](https://pushee.io/docs/migrating-from-onesignal) |

## What Pushee does

- **Push delivery**: APNs and FCM with retries, throughput windows and provider-error handling; rich pushes with images and action buttons; web push and SMS.
- **Campaigns and segments**: compose, target segments, schedule, and see delivery and open rates in one dashboard.
- **Journeys and A/B tests**: automated multi-step flows triggered by user behaviour and custom events.
- **In-app messages, inbox and Live Activities** from the same SDK.
- **User identity**: external ids, tags, identity verification, GDPR export and deletion.
- **REST API, CLI, webhooks and an MCP server** so your backend, scripts and AI agents can do everything the dashboard can.
- **OneSignal migration**: import users and push tokens straight from the OneSignal API, with no re-subscribe.
- **Hosted in Germany**, GDPR-first, no tracking of your users for anyone else.

## Get started

1. Create a project at [pushee.io](https://pushee.io) and add your APNs key and FCM credentials.
2. Install the SDK for your platform (below) and register your first device.
3. Send a test push from the composer or the API.

The [quickstarts](https://pushee.io/docs) take about ten minutes to a first push.

## App SDKs

| Platform | Repository | Install | Docs |
|---|---|---|---|
| iOS (Swift) | [pushee-swift](https://github.com/pusheedotio/pushee-swift) | Swift Package Manager: `https://github.com/pusheedotio/pushee-swift` | [Quickstart](https://pushee.io/docs/quickstart-swift) |
| Android (Kotlin) | [pushee-android](https://github.com/pusheedotio/pushee-android) | `implementation("io.pushee:pushee-android:1.2.0")` ¹ | [Quickstart](https://pushee.io/docs/quickstart-android) |
| Flutter | [pushee-flutter](https://github.com/pusheedotio/pushee-flutter) | `flutter pub add pushee` · [pub.dev](https://pub.dev/packages/pushee) | [Quickstart](https://pushee.io/docs/quickstart-flutter) |
| React Native / Expo | [pushee-react-native](https://github.com/pusheedotio/pushee-react-native) | `npx expo install @pushee/react-native-expo` ¹ | [Quickstart](https://pushee.io/docs/quickstart-expo) |
| Capacitor | [pushee-capacitor](https://github.com/pusheedotio/pushee-capacitor) | `npm install @pushee/capacitor` ¹ | [Quickstart](https://pushee.io/docs/quickstart-capacitor) |
| Cordova | [pushee-cordova](https://github.com/pusheedotio/pushee-cordova) | `cordova plugin add cordova-plugin-pushee` ¹ | [Quickstart](https://pushee.io/docs/quickstart-cordova) |
| .NET MAUI | [pushee-dotnet](https://github.com/pusheedotio/pushee-dotnet) | `dotnet add package Pushee.Maui` ¹ | [Quickstart](https://pushee.io/docs/quickstart-maui) |
| Unity | [pushee-unity](https://github.com/pusheedotio/pushee-unity) | `openupm add com.pushee.sdk` · [OpenUPM](https://openupm.com/packages/com.pushee.sdk/) | [Quickstart](https://pushee.io/docs/quickstart-unity) |

## Server SDKs

| Language | Repository | Install | Docs |
|---|---|---|---|
| Node.js | [pushee-node](https://github.com/pusheedotio/pushee-node) | `npm install @pushee/node` ¹ | [Guide](https://pushee.io/docs/sdk-node) |
| Python | [pushee-python](https://github.com/pusheedotio/pushee-python) | `pip install pushee` ¹ | [Guide](https://pushee.io/docs/sdk-python) |
| PHP | [pushee-php](https://github.com/pusheedotio/pushee-php) | `composer require pushee/pushee-php` · [Packagist](https://packagist.org/packages/pushee/pushee-php) | [Guide](https://pushee.io/docs/sdk-php) |
| Laravel | [pushee-laravel](https://github.com/pusheedotio/pushee-laravel) | `composer require pushee/laravel` · [Packagist](https://packagist.org/packages/pushee/laravel) | [Guide](https://pushee.io/docs/laravel) |
| Go | [pushee-go](https://github.com/pusheedotio/pushee-go) | `go get github.com/pusheedotio/pushee-go` | [Guide](https://pushee.io/docs/sdk-go) |

Or call the [REST API](https://pushee.io/docs/rest-api) directly; the [OpenAPI spec](https://pushee.io/docs/openapi) generates a client for any other language.

## Tools and integrations

| Tool | Repository | Install | Docs |
|---|---|---|---|
| CLI | [pushee-cli](https://github.com/pusheedotio/pushee-cli) | `brew install pusheedotio/tap/pushee` ([tap](https://github.com/pusheedotio/homebrew-tap)) or [release binaries](https://github.com/pusheedotio/pushee-cli/releases) | [CLI docs](https://pushee.io/docs/cli) |
| n8n | [n8n-nodes-pushee](https://github.com/pusheedotio/n8n-nodes-pushee) | Community node `n8n-nodes-pushee` ¹ | Repository README |
| Zapier | [pushee-zapier](https://github.com/pusheedotio/pushee-zapier) | Zapier app | Repository README |
| AI agents (MCP) | — | Remote MCP server `https://pushee.io/mcp` (OAuth) | [AI agents](https://pushee.io/docs/ai-agents) |
| Claude Code plugin | [pushee-claude-code](https://github.com/pusheedotio/pushee-claude-code) | `/plugin marketplace add pusheedotio/pushee-claude-code` | Repository README |

Let Claude Code add push notifications to your app. The plugin brings the MCP server and an `add-push-notifications` skill:

```
/plugin marketplace add pusheedotio/pushee-claude-code
/plugin install pushee@pushee
```

Or connect only the MCP server:

```sh
claude mcp add --transport http pushee https://pushee.io/mcp
```

<sub>¹ Registry release in progress. Until it lands, install from the GitHub repository; its README has the steps.</sub>

## Contributing and security

- Bugs and feature requests: open an issue in the matching SDK repository.
- Security issues: please email [security@pushee.io](mailto:security@pushee.io) instead of opening a public issue.
- All SDKs are MIT licensed.

<p align="center"><sub>Pushee is made by Pixel &amp; Process UG (haftungsbeschränkt), Germany · <a href="https://github.com/pusheedotio/.github/blob/main/CHANGELOG.md">Changelog</a> · <a href="https://pushee.io/imprint">Imprint</a> · <a href="https://pushee.io/privacy">Privacy</a></sub></p>
