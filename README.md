# Awesome App Store Review [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools, guides and real rejection examples for getting iOS apps through Apple's App Review.

Apple's own pages come first, because they are what App Review applies. Then the tools that check an app before you submit (open source and paid, rivals side by side), guides from people who ship apps, rejections developers posted publicly with Apple's message, and where to ask for help.

This list is maintained by [AppScend](https://appscend.ai), which is one of the tools in it. Pull requests for any tool are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Apple's sources](#apples-sources)
- [Tools](#tools)
  - [App Store Connect CLIs and MCP servers](#app-store-connect-clis-and-mcp-servers)
  - [Pre-submission checkers (open source)](#pre-submission-checkers-open-source)
  - [Agent skills for App Review](#agent-skills-for-app-review)
  - [Privacy manifests](#privacy-manifests)
  - [Screenshots](#screenshots)
  - [Commercial services](#commercial-services)
- [Guides and articles](#guides-and-articles)
- [Public rejection examples](#public-rejection-examples)
- [Communities](#communities)

## Apple's sources

In the order you meet them: the rules, preparing the submission, privacy, purchases, the store listing, and what's changing.

- [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) - The full rulebook App Review applies, numbered by section (safety, performance, business, design, legal).
- [App Review](https://developer.apple.com/distribute/app-review/) - Overview of the review process, with the "Avoiding common issues" list that replaced the Common rejections page.
- [App Review Help](https://developer.apple.com/help/app-review/) - Apple's help section for review: preparing, tracking status, contacting App Review and guideline-specific advice.
- [Provide information for a complete review](https://developer.apple.com/help/app-review/before-submitting-for-review/complete-review) - What to put in review notes, demo accounts and attachments so the reviewer can reach every feature.
- [Submit an app](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app) - App Store Connect steps for adding a build to a version and sending it to App Review.
- [Reply to App Review messages](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/reply-to-app-review-messages) - How to read a rejection and answer the reviewer from App Store Connect.
- [Track a submission's review status](https://developer.apple.com/help/app-review/after-submitting-for-review/review-status) - What each review status means while a submission is in App Review.
- [Request an expedited review](https://developer.apple.com/help/app-review/after-submitting-for-review/request-expedited-review) - How to ask for a faster review for a critical fix or a time-bound event.
- [Appeal to the App Review Board](https://developer.apple.com/help/app-review/after-submitting-for-review/appeal-to-the-app-review-board) - When and how to appeal a rejection, including the one-appeal-per-submission rule.
- [App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/) - Explains the privacy label questions and how to answer them for your app and its SDKs.
- [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files) - Reference for PrivacyInfo.xcprivacy, which declares collected data, tracking domains and API reasons.
- [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api) - The API categories that need a declared reason, and the approved reason codes behind ITMS-91053.
- [Third-party SDK requirements](https://developer.apple.com/support/third-party-SDK-requirements/) - SDKs that need their own privacy manifest and signature.
- [Offering account deletion in your app](https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion) - Apple's guidance on guideline 5.1.1(v): apps with account creation must let users delete the account.
- [Sign in with Apple](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple) - Design rules for the Sign in with Apple button and flow, relevant when an app offers third-party login.
- [Auto-renewable Subscriptions](https://developer.apple.com/app-store/subscriptions/) - Apple's subscription guide, including what a paywall must disclose before purchase.
- [Configure In-App Purchases for review in the sandbox](https://developer.apple.com/help/app-review/before-submitting-for-review/configure-in-app-purchases) - Setting up purchases so the reviewer can complete them in the sandbox.
- [Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications) - Required screenshot sizes and counts for each device family.
- [Age ratings values and definitions](https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions) - What each age rating question means and how answers map to a rating.
- [Overview of export compliance](https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance) - When an app's use of encryption needs documentation and how to declare it.
- [TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview) - How beta testing works, including the beta review external testers require.
- [Upcoming Requirements](https://developer.apple.com/support/upcoming-requirements/) - Dated list of new SDK, privacy and submission requirements.

## Tools

### App Store Connect CLIs and MCP servers

- [App Store Connect CLI](https://github.com/rorkai/App-Store-Connect-CLI) - Scriptable `asc` command for builds, submissions, review status and App Store Connect metadata.
- [asc-cli](https://github.com/tddworks/asc-cli) - Swift CLI for App Store Connect with commands for readiness checks and submissions, aimed at agents too.
- [asc-mcp](https://github.com/zelentsov-dev/asc-mcp) - MCP server that exposes the App Store Connect API (versions, builds, review submissions) to AI clients.
- [Blitz](https://github.com/blitzdotdev/blitz-mac) - macOS app with an MCP server that lets a coding agent manage App Store Connect and submit for review.
- [EAS Metadata](https://docs.expo.dev/eas/metadata/) - Keeps App Store listing and review details in a config file and validates them before upload.
- [EAS Submit](https://docs.expo.dev/submit/ios/) - Expo's service for uploading iOS builds to App Store Connect from the command line or CI.
- [fastlane precheck](https://docs.fastlane.tools/actions/precheck/) - Scans App Store listing text for common metadata problems such as placeholder text and broken URLs.
- [fastlane](https://github.com/fastlane/fastlane) - Automates iOS releases, including screenshots (snapshot), metadata upload (deliver) and listing checks (precheck).

### Pre-submission checkers (open source)

- [App Store Compliance Playbook](https://github.com/mjmirza/app-store-compliance) - Documented rejection patterns plus a shell guard that scans a project before submission.
- [Greenlight](https://github.com/RevylAI/greenlight) - Offline scanner for code, privacy manifests and IPA files against App Store and Play rules, with CI output.
- [preflight-ios](https://github.com/uday7981/preflight-ios) - npx tool that checks an iOS project, its IPA, the App Store Connect listing and privacy URLs.
- [Preflight](https://github.com/yunusemreyakisan/preflight) - CLI that checks local iOS, Flutter and React Native project files for submission risks, with CI output.

### Agent skills for App Review

- [app-store-preflight-skills](https://github.com/truongduy2611/app-store-preflight-skills) - Agent skill with per-app-type checklists that scans a project for rejection patterns and applies fixes.
- [app-store-rejection-checker](https://github.com/dabodamjan/app-store-rejection-checker) - Claude Code skill that reads the current guidelines and estimates rejection risks before submission.
- [app-store-review-skill (safaiyeh)](https://github.com/safaiyeh/app-store-review-skill) - Agent skill that walks app code through each App Review Guidelines section; Swift, React Native and Expo.
- [appstore-review-skill (devsemih)](https://github.com/devsemih/appstore-review-skill) - Claude Code plugin that audits projects and builds, and drafts Resolution Center replies to rejections.

### Privacy manifests

- [App Privacy Manifest Fixer](https://github.com/crasowas/app_privacy_manifest_fixer) - Build-phase scripts that analyze and patch privacy manifests for an app and its frameworks.
- [ios_17_required_reason_api_scanner](https://github.com/Wooder/ios_17_required_reason_api_scanner) - Shell scripts that search a Swift project for API calls that need a declared reason.
- [privacy-manifest](https://github.com/stelabouras/privacy-manifest) - Parses an Xcode project or Swift package, finds required-reason APIs and generates a privacy manifest.

### Screenshots

- [app-store-screenshots](https://github.com/ParthJadhav/app-store-screenshots) - Agent skill that scaffolds an editor for framed App Store and Google Play screenshots.
- [fastlane snapshot](https://docs.fastlane.tools/actions/snapshot/) - Captures localized App Store screenshots across devices with UI tests.

### Commercial services

- [AcceptMyApp](https://acceptmy.app/) - Pre-submission risk analysis of metadata and project files, plus reply drafts after a rejection.
- [App Store Reject](https://appstorereject.com/) - Searchable database of rejection reasons and community fixes, with scan and resolve agent skills.
- [AppDrift Rejection Checker](https://appdrift.co/tools/rejection-checker) - Free web check of App Store metadata against common rejection reasons.
- [Appflight](https://appflight.co/) - Audits an IPA or repository for App Store and Play rejection risks, with a free local CLI scan.
- [AppScend](https://appscend.ai/) - Checks an iOS app's code, build and App Store Connect setup against App Review rules; fixes go to your coding agent.
- [Push My App](https://pushmyapp.ai/) - Listing manager with a pre-flight scan of metadata and binary, plus store submission.
- [RejectProof](https://rejectproof.com/) - Browser-based scan of an .ipa for mechanical rejection causes, also available as a CLI.
- [Rork App Store Reviewer](https://rork.com/app-store-reviewer) - AI review check inside the Rork app builder, for Rork projects only.
- [Stora Compliance](https://stora.sh/products/compliance) - Rule-based and AI compliance scan of a repository, part of a release pipeline service.

## Guides and articles

- [App Review Rescue rejection library](https://mpacarroll.github.io/app-review-rescue-site/library/) - Plain-words explainers of the App Store guidelines and Google Play policies that rejections cite most, with usual causes and next steps.
- [App stores best practices](https://docs.expo.dev/distribution/app-stores/) - Expo's notes on store assets, permissions text, sign-in and review details for Expo apps.
- [Build and release an iOS app](https://docs.flutter.dev/deployment/ios) - Flutter's walkthrough from app record to build upload and review submission.
- [Explore App Tracking Transparency](https://developer.apple.com/videos/play/wwdc2022/10166/) - WWDC22 session on what counts as tracking and when the ATT prompt is needed.
- [Get started with privacy manifests](https://developer.apple.com/videos/play/wwdc2023/10060/) - WWDC23 session introducing privacy manifests and required-reason APIs.
- [Getting Through iOS App Review](https://www.revenuecat.com/blog/engineering/getting-through-app-review) - RevenueCat (2018) on submitting early, in-app purchase pitfalls and answering a rejection.
- [How to Avoid App Store Rejections](https://www.revenuecat.com/blog/engineering/how-to-avoid-app-store-rejections) - RevenueCat's list of frequent rejection reasons and what to check for each.
- [How to pass an App Store review](https://adapty.io/blog/how-to-pass-app-store-review/) - Adapty's checklist for subscription apps: price display, trial terms, restore and legal links.
- [Prepare a paywall for app review](https://www.revenuecat.com/docs/tools/paywalls/creating-paywalls/app-review) - What reviewers look for on a subscription paywall: billed amount, terms and restore.
- [Privacy manifests in Expo](https://docs.expo.dev/guides/apple-privacy/) - How to declare required-reason APIs and a privacy manifest from an Expo app config.
- [Publishing to Apple App Store](https://reactnative.dev/docs/publishing-to-app-store) - React Native's steps for preparing a release build and uploading it.
- [The App Store Rejected My App! Now What?](https://www.nami.ml/blog/the-app-store-rejected-my-app-now-what/) - Nami ML (2019) on reading a rejection, replying in App Store Connect and when to appeal.
- [The ultimate guide to App Store rejections](https://www.revenuecat.com/blog/growth/the-ultimate-guide-to-app-store-rejections) - RevenueCat's long guide to avoiding rejections and handling one, with subscription-app focus.
- [Troubleshoot App Store subscription rejections](https://www.revenuecat.com/docs/test-and-launch/app-store-rejections) - Fixes for products not loading and purchase errors that reviewers hit in the sandbox.

## Public rejection examples

Real rejections posted publicly, with Apple's message on the page, ordered by guideline.

- [SwiftyStoreKit #564: 2.1 purchase error](https://github.com/bizz84/SwiftyStoreKit/issues/564) - 2.1 rejection after a subscription purchase failed; Apple's note explains sandbox receipt validation.
- [Flutter #47251: 2.3 Accurate Metadata](https://github.com/flutter/flutter/issues/47251) - Rejection over UIRequiredDeviceCapabilities; commenters fixed it by correcting that Info.plist key.
- [IQKeyboardManager #865: 2.5.1 non-public APIs](https://github.com/hackiftekhar/IQKeyboardManager/issues/865) - Library flagged for private API use; the maintainer removed the references in a later release.
- [Ask HN: 3.1.1 rejection](https://news.ycombinator.com/item?id=47640956) - Solo developer quotes a 3.1.1 rejection for selling premium access through a Stripe link.
- [Apple Forums: 3.1.2 subscription links](https://developer.apple.com/forums/thread/813493) - 3.1.2 rejection for missing Terms of Use and privacy links; reply points to the App Store description.
- [Blog: three 3.1.2 subscription rejections (2017)](https://captaindanko.blogspot.com/2017/06/addressing-app-review-rejections-for.html) - Three quoted subscription rejections (3.1.2) and the disclosures and reply that got approval.
- [Apple Forums: 4.2 Minimum Functionality](https://developer.apple.com/forums/thread/785584) - Web-wrapper app rejected three times under 4.2; App Review staff list reply, call and appeal options.
- [Ask HN: Guideline 4.2.2](https://news.ycombinator.com/item?id=41857401) - Repeated 4.2.2 rejections of a marketplace app judged too close to a web browsing experience.
- [CitySearch-SwiftUI #1: 4.3 Spam](https://github.com/gazolla/CitySearch-SwiftUI/issues/1) - Full 4.3 spam message quoted; the app passed after the developer removed a reused component.
- [Tell HN: HN app rejected under 5.1.1](https://news.ycombinator.com/item?id=24410652) - Hacker News client rejected because COVID-19 stories appeared in its feed; Apple's note quoted.
- [react-native-webview #2040: 5.1.2 cookies](https://github.com/react-native-webview/react-native-webview/issues/2040) - Rejection for collecting cookies in a web view without ATT; workarounds discussed in the thread.
- [Flutter #145269: ITMS-91053](https://github.com/flutter/flutter/issues/145269) - Apple's missing API declaration email quoted in full, with the Flutter team's guidance on manifests.
- [Tailscale #20992: ITMS-91053 in a framework](https://github.com/tailscale/tailscale/issues/20992) - Upload rejected because an embedded framework shipped without its own privacy manifest.

## Communities

- [Apple Developer Forums: App Review tag](https://developer.apple.com/forums/tags/app-review) - Developers post rejections here; App Review staff sometimes answer.
- [Apple Developer Forums: App Review topic](https://developer.apple.com/forums/topics/app-store-distribution-and-marketing/app-store-distribution-and-marketing-app-review) - The App Review subtopic under App Store Distribution and Marketing.
- [Apple Developer Forums: App Store Connect tag](https://developer.apple.com/forums/tags/app-store-connect) - Questions about App Store Connect setup, uploads and submission errors.
- [RevenueCat Community](https://community.revenuecat.com/) - Forum with many threads on subscription and in-app purchase rejections.
- [Expo Discord](https://chat.expo.dev) - Expo's developer chat, including help with EAS builds and store submission.
- [iOS Developers HQ](https://ios-developers.io/) - Slack community for iOS developers, joined by invite request.
- [Hacking with Swift Forums](https://www.hackingwithswift.com/forums) - Swift and iOS forum where release and review questions come up.

## Contributing

Additions and fixes are welcome by pull request: one line per entry, a neutral description, and a working link. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list.
