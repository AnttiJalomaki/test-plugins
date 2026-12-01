# EAS Updates and Distribution

## Publishing updates and bytecode patches

### EAS Update environment is required (SDK 55)

Pass `--environment` on every `eas update` invocation, including CI. For example, `eas update --environment production` selects the production environment.

### Hermes bytecode patches (SDK 55)

Set `expo.updates.enableBsdiffPatchSupport` to `true` in the app config to let `expo-updates` apply bytecode patches to the installed Hermes bundle. The EAS Update Details page shows patch availability for each platform in a published update group.

### Bytecode patches are on by default (SDK 56)

EAS Update bytecode diffing is now enabled by default. To opt out, set `expo.updates.enableBsdiffPatchSupport` to `false` in app config.

## Project templates and Expo Go distribution

### SDK 55 project template and Expo Go (SDK 55)

At release, the default template and store versions of Expo Go stayed on SDK 54, so use `npx create-expo-app@latest --template default@sdk-55` for the template with `src/app` routes and native tabs. During the rollout, get SDK 55 Expo Go from Expo CLI on Android or TestFlight on iOS, where `eas go` can build and upload a copy to your own TestFlight team.

### Expo Go availability (SDK 56)

At release, install the SDK 56 Expo Go build through Expo CLI on Android or through the external TestFlight beta on iOS. [SDK 56 Expo Go for iOS](https://testflight.apple.com/join/GZJxxfUU)

### Expo Go availability (SDK 58; 2026-10-expo-release-notes)

At launch, the SDK 58 Expo Go builds for the App Store and Google Play were scheduled to arrive within a few weeks. [Expo Go release notes](https://expo.dev/changelog/sdk-58#expo-go)

## Build services and backend integration

### EAS integration with Convex (SDK 56)

Run `eas integrations:convex:connect` to install `convex` and provision or link a Convex project with a development deployment. The command writes `CONVEX_DEPLOY_KEY` and `EXPO_PUBLIC_CONVEX_URL` to `.env.local` and sets `EXPO_PUBLIC_CONVEX_URL` in the Production, Preview, and Development EAS environments.

### EAS native build diagnostics (SDK 56)

The EAS Build dashboard shows per-step timings for `xcodebuild` and Gradle, including Xcode compile metrics by module and Gradle task execution times.

## Expo MCP authorization and actions

### Expo MCP connector setup (2026-08-13)

Choose **Connect** in the [Expo connector directory entry](https://claude.ai/directory/connectors/expo) and sign in once with your Expo account. The same authorization works across the linked platform's Desktop, web, mobile, Cowork, and Code clients.

### Team approval and plan limits (2026-08-13)

If a Team plan shows **Request** in place of **Connect**, use it to ask an admin to enable the connector for the organization. Expo includes MCP usage on the Free plan and gives paid plans higher limits, with one shared allowance per billing account.

### Remote EAS and app store actions (2026-08-13)

From the connector, including on mobile, you can start a production iOS build and check its status, submit the latest iOS build to TestFlight, or run a deploy workflow and inspect its logs. You can also read App Store reviews and Google Play ANRs, and preview an App Store review reply before it is posted publicly.

### Expo MCP access to module actions and EAS diagnostics (SDK 55)

Expo MCP can install module commands exposed in Expo CLI's `Shift+M` menu and query EAS build diagnostics. It can also retrieve TestFlight crashes and feedback when an App Store Connect key is associated with the Expo account.

### Project and simulator tools (2026-08-13)

With an Expo project open in a coding agent, the connector can search Expo docs and install version-compatible packages. Screenshots, tap automation, React Native DevTools, and the Expo Router sitemap require a dev server running alongside the simulator.
