# Privacy Policy — Personal Furniture Catalog App

This is a personal, non-commercial application used only by its developer
(the account owner) to build a private, local catalog of furniture items
saved to their own Pinterest board.

## What data this app accesses

With the account owner's own Pinterest login and consent (via Pinterest's
official OAuth flow), this app reads:
- The names/titles of the account owner's own Pinterest boards
- Pins (images, titles, notes, links) on one board the owner selects

## What this app does with that data

- Pin images and metadata are downloaded and stored **only on the account
  owner's own local computer**.
- The data is used to generate a local HTML catalog file for the owner's
  personal reference (e.g. cataloging furniture for resale or organization).
- Pin images may be sent to Anthropic's Claude API (an AI vision service)
  solely to classify furniture type in a photo. See Anthropic's privacy
  policy at https://www.anthropic.com/legal/privacy for how they handle
  data sent to their API.

## What this app does NOT do

- It does not share, sell, publish, or transmit any Pinterest data to any
  third party other than the Anthropic API call described above.
- It does not access any Pinterest account other than the developer's own.
- It has no server component and no database — all data stays local.
- It does not use data for advertising or analytics.

## Data retention and deletion

All downloaded data is stored locally in the app's own working directory.
The account owner may delete it at any time by deleting that directory.
Revoking the app's access from Pinterest account settings immediately
stops any further API access.

## Contact

For questions about this app, contact the developer at:
aminimalistartling@gmail.com
