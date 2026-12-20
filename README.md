# MARVIS

A personal to-do list and voice journal built around a glowing orb. The whole app is one HTML file that runs inside Claude as an artifact, and it works on a phone.

![The MARVIS orb](thumb.jpg)

## What it does

**Today** is just the orb and your list.

- Tap the orb for a spoken briefing: what's done, what's left, and when the next list comes.
- You get at most three to-dos at a time. Swipe a card left or right when it's done; an Undo shows for a few seconds. Tap a card to see why it matters.
- New lists are built three times a day, at times you pick (8 AM, 2 PM and 9 PM by default). Clear all three and you can ask for three more. At night you also get a short wind-down routine.

**Journal** opens like a book, its cover swinging open on the spine to today's page.

- Talk or type. MARVIS answers out loud, and anything you say you need to do goes on your list.
- Tap the date, or tap Journal again, to pick any day from a calendar. That day's page shows the to-do list, what didn't get done, and a short summary of what you told it.

**Settings** sit behind the spinning cog in the top right: the assistant's name, a color wheel that recolors the whole app, dark or light mode, voice, speaking speed, how hard it pushes you (Gentle, Firm or Drill sergeant), and your list times. You can also rebuild today's list or erase everything.

## How it works

`index.html` is the entire app: plain HTML, CSS and JavaScript, with no build step and no libraries. The only outside files are two Google Fonts, Oxanium and Exo 2. The orb is a WebGL shader, with a CSS fallback for devices without WebGL.

Inside Claude, the page uses the artifact runtime (`window.claude.use`):

| Capability | What MARVIS uses it for |
|---|---|
| `db` | Saving your profile, daily lists and journal, private to you |
| `user` | Your user id, so everyone who opens it gets their own data |
| `sample` | Asking Claude to build lists, reply to journal entries and summarize past days |
| `tts` | Speaking briefings and replies |
| `dictation` | Talking instead of typing |

Opened as a plain file in a browser, MARVIS saves to that browser's local storage instead. The Claude-powered parts (building lists, replies, summaries and voice) are off there.

## Run it

- **In Claude:** create an artifact from `index.html`, or open a shared MARVIS link. Each person who opens it sets up their own profile, and their lists and journal stay private to them.
- **In a browser:** open `index.html` directly to see the interface and try the list and journal with local storage.

## Texts when the app is closed

The page can't send anything while it's closed. The original copy pairs it with a separate Claude Code cloud scheduled task that runs a few minutes before each list time. The task reads the saved profile and journal, builds the list, saves it back to the app and texts it to a phone through an email-to-text gateway. That task holds a personal phone address, so it isn't in this repo; set up your own if you want texts.

## Files

- `index.html`: the app
- `thumb.jpg`: the preview picture shown for the artifact
