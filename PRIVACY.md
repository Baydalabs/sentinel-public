# Sentinel privacy

Last updated 26 November 2026.

Sentinel shows a few friends whether you are free to talk. It has no accounts, no ads, no tracking and no server
of its own.

## What is stored and who sees it

- Your name, avatar colour, phone number (if you add one), crew code and status (for example Free, Driving or
  At the gym, with when it ends) are saved in Apple's iCloud (CloudKit) for this app.
- Anyone who uses Sentinel with your crew code can see them. Share the code only with friends.
- When you become free or start driving, a small note saying so is saved in the same place, so friends who turned
  on alerts for you get one notification.
- Your iCloud identity is used as an anonymous ID. Sentinel never sees your Apple ID email.

## Location and motion

Sentinel uses your phone's motion and, if you turn on "Show Driving automatically", coarse location changes and
whether CarPlay or your car's Bluetooth is connected, on the phone, to notice when you are driving. Your location
is never saved or sent anywhere. Only the status "Driving" is shared with your crew.

## Updates

Sentinel reads one small public file from this repository (`latest.json`, the newest build number) to tell you
when an update is out. Nothing about you is sent.

## Deleting your data

Leave your crew in Sentinel's Settings, then delete the app. To have everything removed, email the developer
using the feedback address in TestFlight.
