# 🦊 Fox Tales

A simple chat room for small teaching groups. Students in the room and on Zoom open one link
in any browser (Mac, Windows, Chromebook, phone). There's nothing to install and no account to make.

- **The teacher sets the room.** On the home page, use *Start a room* and type a room name.
- **Students** go to the home page, type the room name and their own name under *Join a room*, and chat.
  Or they can open a direct link to the room, which the teacher can paste into Zoom chat or email.
  Their name is remembered next time.
- **Mistyped room names are caught.** If a room doesn't exist, students see "Room not found" with
  *Try again* (back to the home page with the name filled in) or *Create this room*.
- Messages are kept, so anyone who joins late sees what was said earlier.
- A "Here now" list shows who has the room open.
- Web addresses in messages become clickable links.

It's a plain static site (`index.html`, `style.css`, `app.js`, `config.js`) with
[Supabase](https://supabase.com) (free tier) storing and delivering the messages.

## Setup (about 10 minutes)

1. **Create a Supabase project:** sign up at supabase.com, then choose *New project*. Any name and region is fine.
2. **Create the messages table:** in your project, open *SQL Editor* → *New query*,
   paste in all of [`supabase/schema.sql`](supabase/schema.sql), and click *Run*.
   If Supabase asks about Row Level Security, choose *Run and enable RLS*.
3. **Set your teacher passcode:** in a new query, paste [`supabase/set-passcode.sql`](supabase/set-passcode.sql),
   replace `YOUR-PASSCODE-HERE` with your passcode, and click *Run*.
   Then delete that query from the SQL Editor's saved list, because it contains your passcode.
4. **Connect the site:** open *Project Settings* → *API Keys* and copy the **Project URL** and the
   **Publishable key** (starts with `sb_publishable_`) into `config.js`:
   ```js
   window.FOX_TALES_CONFIG = {
     supabaseUrl: "https://xxxx.supabase.co",
     supabaseAnonKey: "sb_publishable_...",
     appName: "Fox Tales",
   };
   ```
   The publishable key is designed to be public, so it's fine for it to sit in this file.
   **Never** use the *secret* key here. The older "anon" key also works until Supabase retires it.
5. **Put the four files on any web host:** your own host, GitHub Pages, Netlify and so on.
   There's no build step.

If `config.js` is left blank, the app runs in **demo mode**. Messages are then only shared between tabs
in the same browser, which is handy for trying it out locally:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Installing it as an app (PWA)

Fox Tales can be added to a phone's home screen and opens full screen, like an app. Nothing needs installing
from an app store.

- **iPhone / iPad (Safari):** Share button → **Add to Home Screen**. The home page shows this tip on iPhones.
- **Android (Chrome) and desktop Chrome/Edge:** an **Install** button appears on the home page
  (or use the browser menu → *Install app* / *Add to Home screen*).

Opening the app shows a **Rejoin** button for the last room used. With no internet it shows a
friendly "You're offline" page. The app keeps no copies of the site, so updates still arrive straight away.
On iPhones, the installed app keeps its own saved name and teacher passcode, separate from Safari.

Files: `manifest.json` (name, colours, icons), `sw.js` (offline page only), `offline.html`, and `icons/`.
The icons are a placeholder fox; to change them, replace the PNGs in `icons/` with the same sizes.

## Automatic deploys

`.github/workflows/deploy.yml` uploads the site to the web host over FTPS every time `main` changes,
so merged pull requests go live by themselves. It needs three repository secrets
(*Settings → Secrets and variables → Actions*): `FTP_SERVER`, `FTP_USERNAME` and `FTP_PASSWORD`.
Use an FTP account whose directory is the site's own folder, so the upload can't touch anything else.
To re-run it by hand: *Actions → Deploy to foxtales.me → Run workflow*.
Each deploy also stamps `index.html`'s links to `style.css`, `config.js` and `app.js` with the commit
(`?v=1a2b3c4` instead of `?v=dev`), so browsers always load the new versions after an update.

## Using it in class

- Make the link before the session and paste it into the Zoom chat, an email, or on the board.
  Links look like `https://your-site/?room=tuesday-writers`.
- Reusing the same room name next week brings back the earlier conversation.
- **Clearing a room:** click *Teacher tools* (bottom of the left panel), enter your passcode, then *Clear room*.
  Every message in that room is deleted for everyone, and students' screens empty straight away.
  Your browser remembers the passcode until you click *Lock teacher tools*, so don't unlock on a shared computer.
- **Sharing files:** everyone in a room (teacher and students) has a 📎 button next to the message box.
  Click it (or drag files onto the chat) to share up to 10 files at a time, each up to 50 MB. Each file
  becomes its own message; anything typed in the message box is sent as a caption with the first one.
  Files that are too big or not allowed are skipped, and you're told which. Images show a preview in the chat. Clicking any file downloads it
  under its original name. Allowed: images (PNG, JPG, GIF, WebP, AVIF, SVG), video (MP4, MOV, MPG, AVI, WebM),
  camera raw photos (NEF, NRW, CR2, CR3, CRW, ARW, SRF, SR2, RAF, ORF, RW2, PEF, RWL, 3FR, IIQ, X3F, SRW, RAW, DNG)
  and iPhone HEIC/HEIF, audio (MP3, WAV, M4A), documents (PDF, Word, Excel, PowerPoint, OpenDocument, TXT, RTF, CSV, Markdown),
  design (PSD, AI, INDD, IDML, FIG, EPS, Affinity AF, AFDESIGN, AFPHOTO, AFPUB), fonts (OTF, TTF, WOFF), web (HTML, CSS, JS, JSON) and ZIP.
  Programs and installers can't be shared. Files can only be shared in rooms that exist.
  *Clear room* and deleting a room (teacher only) also delete its files.
- **Teacher's messages stand out:** with teacher tools unlocked, your messages (and files) get a **Teacher**
  badge and a highlighted bubble. The database checks the passcode before marking a message, so students
  can't fake it.
- **Managing rooms:** click *Teachers: manage rooms* at the bottom of the home page (or *Manage all rooms*
  in a room's teacher tools) and enter your passcode. You'll see every room with its message count and
  when it was last used. *Delete* removes a room and all its messages; anyone inside it is told the room is closed.
- To change the passcode, run `supabase/set-passcode.sql` again with the new one.
- **Upgrading from an earlier version?** Run whichever of these your database doesn't have yet, in the SQL Editor:
  [`supabase/rooms.sql`](supabase/rooms.sql) (room list, so "Room not found" works) and
  [`supabase/manage-rooms.sql`](supabase/manage-rooms.sql) (the teacher's Manage rooms page).
  To mark the teacher's messages, run [`supabase/teacher-messages.sql`](supabase/teacher-messages.sql).
  For file sharing, also run [`supabase/files.sql`](supabase/files.sql) and deploy the Edge Function in
  [`supabase/functions/files`](supabase/functions/files) as `files`, with **Verify JWT turned off**
  (it checks the teacher passcode itself).
  All of these are safe to run more than once.

## Notes

- Anyone with a room's link can read and post in it. Only someone with the teacher passcode can clear a room.
  The check happens in the database, so hiding or showing the button doesn't matter for security.
- In demo mode, any passcode unlocks the teacher tools.
- Each room shows its latest 300 messages.
- Brand colours are CSS variables at the top of `style.css`. The app name comes from `config.js`.
