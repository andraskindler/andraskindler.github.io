---
layout: post
title:  Set up PostHog on iOS to track exactly what you want
date:   2026-08-19
categories: 
slug: posthog-ios-sdk-filter-event-properties
excerpt: The PostHog iOS SDK collects a lot of properties for each event tracked. I use this piece of code to take control over what property is sent exactly.
og_image: /assets/images/og/og-set-up-posthog-ios-sdk-define-properties.png
deprecated: false
main_page: true
---

I use PostHog in many of my projects. It has a generous free plan, excellent feature set both for web and product analytics, GDPR compliant, and offers flexible configuration. Plus, their logo is a hedgehog.

Setup is also quite straightforward, but on iOS, the PostHog SDK automatically tracks certain events with tons of automatically collected parameters assigned to each event out of the box. When integrating into my new app ScreenshotMark, I checked the first event emitted: it contained 41 properties by default. None of which was assigned by me!

There's a plethora of options available via the website or the SDK config, sadly picking the automatically collected props is not one of them. So how can I only collect what I need? 

> 💡 Certain product analytics features might not work after implementing.

## Default tracking behaviour
After integrating the SDK, the individual events can be seen in the web admin, on the Activity page. Automatically collected and/or populated properties (known as *Posthog properties*) are marked with a tiny PH logo. For my use case, a subset of them was useful, and some were unnecessary.

It is also useful to log what is sent to PostHog in the iOS app:
1. set `config.debug = true` to enable verbose logging when initializing the SDK.
2. Log properties (and everything else needed) in `setBeforeSend()`:
```
config.setBeforeSend { event in
  ...
  print(event.properties)
  ...
}
```

Do not ship to prod with these on.

## Customizing what property to track[^1]

During initialization, PostHog offers two options for defining the list of parameters collected:
- `PostHogPropertiesSanitizer`: more focused, but it is deprecated[^2]. Do not implement this.
- `setBeforeSend()` was introduced in 2025 in v3.28.0. This is what I use.

### Dropping every property
The `setBeforeSend()` function is called for each and every event, before they are sent or cached. It can be set on the PostHogConfig instance, during initialization. It provides read and write access to the `event` object, with all its properties. The following piece of code clears the entire property dict:

```
config.setBeforeSend { event in
  ...
  event.properties = [:]
  ...
}
```

> ⚠️ This drops **every** property, including custom defined ones as well.

### Cherrypicking what you need
First, define which property keys you want to keep. Filtering is applied to every property, so don't forget to include custom keys as well.

```
private static let baseKeys: Set<String> = [
  "$os_version",
  "$device_model",
  "$app_build",
]

private static let appKeys: Set<String> = [
  "source",
  "type",
]
```

Then simply run a filter on the property dictionary:
```
config.setBeforeSend { event in
  event.properties = event.properties.filter { baseKeys.contains($0.key) || appKeys.contains($0.key) }    
  return event
}
```

This method is future-proof: as it filters every property that's not explicitly defined, properties introduced in future updates will not be sent automatically.

## Remaining PostHog properties
Certain PostHog properties might still show up in the events when viewed on the webpage. These are usually populated in PostHog's backend, enriching your property set. For example, I had certain location-related properties (like *Longitude* and *Latitude*), because a GeoIP enrichment was active.

Look through the settings to turn these off.

## Wrapping up
PostHog is super powerful, and having a good understanding of what is collected is essential both for a well-functioning analytics, and for adequate user privacy. Reviewing and customizing every configuration page on the website, and fine-tune the SDK configuration are both highly recommended, in general. On top of this, the SDK is actually [open-source](https://github.com/PostHog/posthog-ios/).

----
[^1]: Tested with PostHog iOS SDK version 3.69.6.
[^2]: [Source code](https://github.com/PostHog/posthog-ios/blob/8497f6ea218b14c348a353f2bafbb26069e9da2c/PostHog/PostHogConfig.swift#L214)