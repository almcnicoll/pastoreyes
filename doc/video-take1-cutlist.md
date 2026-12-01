# Google verification video, take 1: cut list

Saved in case we prefer editing take 1 over retaking. Not committed.

Times come from the session transcript. Recording started about 20:02:24, so m:ss is time from the start of the recording.
Each timestamp is when an action was *issued*, so allow about +/-10 s. Scrub to the on-screen marker.
After your manual pause I only know relative times: **A** = first frame of Settings > Google showing the calendar dropdown (20:12:38).

## Before the pause (m:ss)

| # | Cut | Why | Marker |
|---|---|---|---|
| 1 | 1:51 -> 2:20 | Waiting for your OK to grant | "Sign in to almcnicoll.co.uk" screen: keep ~3 s, cut to the consent screen |
| 2 | 3:24 -> 3:36 | "Inga" search found nothing | Dialog open, "Inga" typed, "No contacts found"; resume at "Haalen" |
| 3 | 4:27 -> the pause | Contact Sync "All caught up"; Settings "No editable calendars found" | Cut everything from clicking Contact Sync onward, incl. the long static wait |

Optional trims: ~0:20-0:30 homepage scroll; dashboard hold 2:51-3:10 down to ~5 s.

## After the resume (A+m:ss)

| # | Cut | Why | Marker |
|---|---|---|---|
| 4 | resume -> A | Static page while you sorted things | Start at the calendar dropdown |
| 5 | A+1:09 -> A+1:19 | Mis-click on a phone number | Contact list, click, empty tab; resume at Al's contact page |
| 6 | A+1:52 -> A+4:22 (~2:30) | Sync to Calendar broken until fixed and deployed | From the first dead Sync click to just before the working click ("Synced to Google Calendar") |
| 7 | A+4:31 -> A+4:45 | Google Calendar "Welcome" dialog | Dialog until "Got it" |
| 8 | A+4:46 -> A+4:56 | Event popup didn't open on first click | Month view idle; resume at the popup showing "Birthday" |
| 9 | A+5:11 -> A+5:20 | Page-load wait before Edit | Optional |
| 10 | ~A+6:33 -> A+6:43 | Google "better notifications" prompt | Month view with prompt |
| 11 | ~A+6:45 -> A+7:15 | PastorEyes still showed "Birthday lunch" while I investigated | Keep a couple of seconds, jump to the reload showing "Birthday dinner" |
| 12 | ~A+7:25 -> A+7:35 | Idle before Add Date | Optional |
| 13 | ~A+8:00 -> A+8:10 | Waiting for the delete confirm box | After clicking Delete, before "Key Date deleted." |

## Remove and retake (bug fixed since)

- Scene 10 from loading Settings > Google through the Linked apps page (~20:21:10 -> 20:23:09): it showed "Connected" after disconnecting, plus a calendar error. Fixed in c364df8.
- The tail after the privacy page (20:23:33 onward) until OBS was stopped.

## Pixelate

- ~1:13-1:26 account chooser shows a personal address.
- 1:26-1:48 unverified-app warning shows the developer email.
- 2:23-2:50 consent screen shows the developer email.
