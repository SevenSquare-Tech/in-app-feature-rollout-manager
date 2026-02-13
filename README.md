# In-App Feature Rollout Manager

Flutter / Dart Client for Unleash Feature Flags
Version: 1.9.8

---

## Overview

In-App Feature Rollout Manager is a Flutter/Dart client library
designed to work seamlessly with:

- Unleash Proxy
- Unleash Edge
- Unleash Frontend API

It enables controlled feature rollouts, A/B testing, and remote
feature toggling in Flutter applications with minimal overhead.

This package is ideal for managing feature flags dynamically
without redeploying your app.

[Step-by-step Guide to Implement an In-App Feature Rollout Manager in Flutter.](https://www.sevensquaretech.com/implement-in-app-feature-rollout-manager-flutter-with-github-code/)
---

## Key Features

- Feature flag evaluation in Flutter apps
- Compatible with Unleash Proxy & Edge
- Remote feature rollout control
- Event-driven architecture
- Persistent state using SharedPreferences
- Lightweight and production-ready
- Fully compatible with Flutter 3+

---

## Installation

Add the dependency to your pubspec.yaml:

dependencies:
in_app_feature_rollout_manager: ^1.9.8

Then run:

flutter pub get

---

## Environment Requirements

Dart SDK:

> = 2.18.0 < 4.0.0

Flutter:

> = 3.0.0

---

## Dependencies

- http
- events_emitter
- shared_preferences
- uuid

---

## Basic Usage

import 'package:in_app_feature_rollout_manager/in_app_feature_rollout_manager.dart';

final featureManager = FeatureRolloutManager(
proxyUrl: 'https://your-unleash-proxy-url',
clientKey: 'your-client-key',
appName: 'your-app-name',
);

await featureManager.initialize();

bool isEnabled = featureManager.isEnabled('new_feature');

---

## Feature Evaluation

if (featureManager.isEnabled('dark_mode')) {
// Enable dark mode feature
}

---

## Event Handling

featureManager.on('ready', () {
print('Feature flags are ready');
});

featureManager.on('update', () {
print('Feature flags updated');
});

---

## Persistence

The package uses SharedPreferences to cache feature states locally,
ensuring fast startup and offline access to the last known values.

---

## Testing

Run tests using:

flutter test

---

## Linting

This project follows Flutter recommended lint rules using
flutter_lints.

---

## Use Cases

- Gradual feature rollouts
- Kill switches for production issues
- A/B testing
- Beta feature access
- Remote configuration
