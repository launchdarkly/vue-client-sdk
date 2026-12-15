# Use [@launchdarkly/vue-client-sdk](https://www.npmjs.com/package/@launchdarkly/vue-client-sdk) instead of this package.

The `launchdarkly-vue-client-sdk` project has been renamed `@launchdarkly/vue-client-sdk` and all future releases will be made from the
[new repository](https://github.com/launchdarkly/js-core/tree/main/packages/sdk/vue). Please consider upgrading and filing issues
and requests in that repository's [issue tracker](https://github.com/launchdarkly/js-core/issues).
# ☝️☝️☝️☝️☝️☝️

# LaunchDarkly Client-side SDK for VueJS

[![Build and Test](https://github.com/launchdarkly/vue-client-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/launchdarkly/vue-client-sdk/actions/workflows/ci.yml)

## LaunchDarkly overview

[LaunchDarkly](https://launchdarkly.com/?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme) is a feature management platform that serves trillions of feature flags daily to help teams build better software, faster. [Get started](https://launchdarkly.com/docs/home/getting-started?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme) using LaunchDarkly today!

[![Twitter Follow](https://img.shields.io/twitter/follow/launchdarkly.svg?style=social&label=Follow&maxAge=2592000)](https://twitter.com/intent/follow?screen_name=launchdarkly)

## Supported Vue versions

This SDK supports Vue 3.2 and newer versions.

Additionally, refer to the [JavaScript SDK README](https://github.com/launchdarkly/js-client-sdk#browser-compatibility) to learn more about browser compatibility.

## Getting started

Refer to the [SDK documentation](https://launchdarkly.com/docs/sdk/client-side/vue?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme#getting-started) for instructions on getting started with using the SDK.

Please note that the Vue SDK has two special requirements in terms of your LaunchDarkly environment. First, in terms of the credentials for your environment that appear on your [Account Settings](https://app.launchdarkly.com/settings/projects) dashboard, the Vue SDK uses the "Client-side ID" - not the "SDK key" or the "Mobile key". Second, for any feature flag that you will be using in Vue code, you must check the "Make this flag available to client-side SDKs" box on that flag's Settings page.

## Learn more

Read our [documentation](https://launchdarkly.com/docs/home?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme) for in-depth instructions on configuring and using LaunchDarkly. You can also head straight to the [reference guide for this SDK](https://launchdarkly.com/docs/sdk/client-side/vue?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme) or our [code-generated API documentation](https://launchdarkly.github.io/vue-client-sdk/).

This SDK builds upon the [JavaScript SDK](https://github.com/launchdarkly/js-client-sdk), supporting all of the same functionality, but using Vue's Composition API to add providers additional conveniences. While using this SDK you may need to directly interact with the underlying JavaScript SDK. For more information on how to use the JavaScript SDK and its characteristics, see the [SDK's README](https://github.com/launchdarkly/js-client-sdk/blob/main/README.md).

## Testing

We run integration tests for all our SDKs using a centralized test harness. This approach gives us the ability to test for consistency across SDKs, as well as test networking behavior in a long-running application. These tests cover each method in the SDK, and verify that event sending, flag evaluation, stream reconnection, and other aspects of the SDK all behave correctly.

## Contributing

We encourage pull requests and other contributions from the community. Check out our [contributing guidelines](CONTRIBUTING.md) for instructions on how to contribute to this SDK.

## About LaunchDarkly

- LaunchDarkly is a continuous delivery platform that provides feature flags as a service and allows developers to iterate quickly and safely. We allow you to easily flag your features and manage them from the LaunchDarkly dashboard. With LaunchDarkly, you can:
  - Roll out a new feature to a subset of your users (like a group of users who opt-in to a beta tester group), gathering feedback and bug reports from real-world use cases.
  - Gradually roll out a feature to an increasing percentage of users, and track the effect that the feature has on key metrics (for instance, how likely is a user to complete a purchase if they have feature A versus feature B?).
  - Turn off a feature that you realize is causing performance problems in production, without needing to re-deploy, or even restart the application with a changed configuration file.
  - Grant access to certain features based on user attributes, like payment plan (eg: users on the ‘gold’ plan get access to more features than users in the ‘silver’ plan). Disable parts of your application to facilitate maintenance, without taking everything offline.
- LaunchDarkly provides feature flag SDKs for a wide variety of languages and technologies. Read [our documentation](https://launchdarkly.com/docs/sdk?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme) for a complete list.
- Explore LaunchDarkly
  - [launchdarkly.com](https://launchdarkly.com/?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme 'LaunchDarkly Main Website') for more information
  - [docs.launchdarkly.com](https://launchdarkly.com/docs/home?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme 'LaunchDarkly Documentation') for our documentation and SDK reference guides
  - [apidocs.launchdarkly.com](https://apidocs.launchdarkly.com/ 'LaunchDarkly API Documentation') for our API documentation
  - [blog.launchdarkly.com](https://launchdarkly.com/blog?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=vue_client_sdk&utm_content=vue_client_sdk_readme 'LaunchDarkly Blog Documentation') for the latest product updates

## Development

To run locally, clone this repository and run `npm i` then `npm start`. Run unit tests with `npm test` and lint with `npm run lint`.
