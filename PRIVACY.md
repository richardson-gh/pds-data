# PdS – Privacy Policy

*Last updated: 13 December 2026*

PdS is a personal, non-commercial map app for the Portes du Soleil and Dents du Midi, shared with family and
friends through TestFlight. This policy explains what happens to your information when you use it.

## In short
- **PdS shares no personal data with the developer or with any third party.** The only exception is the people
  you choose to share with, through the app's sharing features, for example your location with your friends group.
- There are no accounts, advertising, analytics, tracking or cookies, and nothing is sold.
- What you add (notes, corrections, your own places) stays on your devices and in **your own iCloud account**.
  The developer cannot see it.

## Your location
PdS uses your device's location to show where you are on the map and to sort nearby places by distance. This
happens on your device and the location is not sent anywhere, except as described under *Friends*. The app uses
your location in the background only while you are live-sharing it, and iOS shows that sharing is on. You can
stop at any time.

## Your notes and places
Notes, corrections to place details, places you add and links to Google Maps places are stored on your device
and synced between your own devices through your **private iCloud database** (Apple CloudKit). Only you can read
this data: neither the developer nor other users can access it. Turning off iCloud for PdS keeps it on the
device only.

## Friends (sharing with other users)
You only share anything if you create or join a friends group. A group can only be joined by people you invite
through Apple's iCloud sharing.
- **Your location:** when you choose *Pin my location* or *Live share*, it is shared with the members of your
  group. It is stored in the group's shared iCloud space using iCloud's encrypted fields, and deleted when it
  expires or when you stop sharing.
- **Meetup points**, with their time and notes, are shared with the group.
- **Your name and colour** are shown to the other members.

The group's data sits in the iCloud account of the person who created it, and only accepted members can read
it. The developer cannot access it. Leaving a group, or stopping sharing, removes your location from it.

## Services the app contacts
To work, the app downloads data from the services below. Like any web request, these reveal your device's IP
address and what is being downloaded (for example, which map area). The app does not send them your name,
your location, any identifier or any of your data.

| Service | Why | When |
|---|---|---|
| OpenFreeMap (`tiles.openfreemap.org`) | Background map | When the map is shown, or the offline map is downloaded |
| Amazon Web Services (`s3.amazonaws.com`) | Terrain for relief shading | When relief shading is on or saved offline |
| GitHub (`github.com`) | Pistes, lifts, paths and places data updates | At most once a day on Wi-Fi, or when you tap *Check now* |
| Apple iCloud | Syncing your data and friends groups | When iCloud is enabled |

**Google Maps (optional).** Only when you share a Google Maps place into PdS, or tap *Refresh from Google*, the
app sends that place's link, name and position to Google (Google Maps and the Places API) to fetch its details.
Your own location is never sent. Google's [privacy policy](https://policies.google.com/privacy) applies to those
requests.

Links that you open from a place, such as a website, Google Maps or OpenStreetMap, open in other apps under
their own privacy policies.

## TestFlight
While PdS is distributed through Apple's TestFlight, Apple may give the developer crash reports, basic usage
information (such as installs and sessions) and any feedback or screenshots you choose to send. This is
governed by Apple's TestFlight terms and privacy policy, and you can turn sharing off in the TestFlight app.

## Children
PdS is not aimed at children and collects no data about anyone.

## Changes
Any changes to this policy will be published on this page, with a new date at the top.

## Contact
Questions about privacy: open an issue at
[github.com/richardson-gh/pds-data/issues](https://github.com/richardson-gh/pds-data/issues), or send feedback
through TestFlight.
