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

**Settings** sit behind the spinning cog in the top right: the assistant's name, a color wheel that recolors the whole app, dark or light mode, voice, speaking speed, how hard it pushes you (Gentle, Firm or Drill sergeant), and your list times. You can also rebuild today's list or erase everything, and set up or change your texts.

**Texts.** Setup ends with an optional step that sends your list to your phone three times a day, even when the app is closed:

1. **Send from.** Use your main Gmail, or make a new Gmail just for MARVIS and connect that one to Claude instead. The page asks Claude for access to your Gmail. Claude's Gmail connector signs in to one Google account, so a new MARVIS-only account becomes the one Claude uses everywhere.
2. **Send to.** Your phone, through your carrier's text-by-email address (T-Mobile, Verizon, US Cellular, or one you type in), or any email address. AT&T ended text-by-email in June 2025, and Verizon plans to end it in March 2027, so email is the fallback. Tap **Send a test** to check it.
3. **Every day.** MARVIS creates a scheduled task in your own Claude account that runs a few minutes before each list time, builds the list, saves it back to the app and sends it. Sent messages are filed under a Gmail label called `marvis`. You can turn it off in Settings or see it in Claude's Scheduled tasks. If the page can't create the task, it gives you the setup to paste into a new scheduled task by hand.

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
| `mcp` | With your OK, your Gmail connector (send the test text, file it under `marvis`) and Claude's scheduled tasks (create, update or remove your daily texts task) |

Opened as a plain file in a browser, MARVIS saves to that browser's local storage instead. The Claude-powered parts (building lists, replies, summaries and voice) are off there.

## Run it

- **In Claude:** create an artifact from `index.html`, or open a shared MARVIS link. Each person who opens it sets up their own profile, and their lists and journal stay private to them.
- **In a browser:** open `index.html` directly to see the interface and try the list and journal with local storage.

### Put it on your phone like an app

MARVIS has no app store listing. You give it a Home Screen icon that opens it with one tap.

**iPhone (Safari)**

Claude gives every artifact page its own app details: the name, an icon, and "open full-screen at this page". Safari's Add to Home Screen picks those up, but only from the artifact page itself. Make the icon anywhere else and it opens that page instead, often an empty MARVIS chat.

1. Copy your MARVIS link (it starts with `https://claude.ai/artifact/`).
2. Open **Safari**, paste the link into the address bar and go. Paste it rather than tapping a link: on an iPhone with the Claude app, a tapped `claude.ai` link opens the Claude app instead of Safari.
3. Wait until MARVIS shows, and check that the address bar starts with `claude.ai/artifact`. Then press and hold that link in Safari's address bar, tap **Share** in the menu that pops up, then tap **Add to Home Screen**.
4. Keep **Open as Web App** on, then tap **Add**.
5. Open MARVIS from the new icon and sign in to Claude there once if it asks. The icon keeps its own sign-in, separate from Safari.

Don't make the icon with the Shortcuts app or from inside the Claude app. Both open MARVIS in the Claude app, which shows artifacts on top of a chat, so closing MARVIS leaves you in that chat.

**Sound on phones:** Claude starts every visit on a phone with sound off and shows its own speaker button at the top of MARVIS. Tap it once to hear the briefing and voice previews. MARVIS tells you when sound is off.

**Android (Chrome)**

1. Copy your MARVIS link, open **Chrome**, paste it into the address bar and go. Sign in to Claude if asked.
2. Check that the address bar starts with `claude.ai/artifact`, then tap the **⋮** menu, then **Add to Home screen** (on some phones it says **Install app**), and confirm.
3. Open MARVIS from the new icon. If it opens a chat instead, the icon was made from the wrong page: remove it and make it again from your link.

The app shows these steps too: as the last setup step when you set it up on a phone, and any time under Settings, On your phone.

Your profile, lists and journal live in your Claude account, so your phone and a computer show the same MARVIS.

Friends need the link shared with them first. Each person who opens it gets their own private setup.

## Texts when the app is closed

The page itself can't send anything while it's closed, so the texts come from a scheduled task in each person's own Claude account, created in the Texts step. Its instructions are built in the page (`plannerPrompt` in `index.html`) with your times, time zone and address filled in. Your phone number stays in your private profile and your own scheduled task; it is never part of the app's code.

If you run your own copy, set `APP_LINK` near the top of the texts code in `index.html` to your artifact's link, since the scheduled task reads your lists through it.

## Files

- `index.html`: the app
- `thumb.jpg`: the preview picture shown for the artifact
