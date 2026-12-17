# TrackCleaner — user guide

TrackCleaner makes a radio-clean version of a song. It separates the vocal from the music,
listens to the words, finds the profanity, and ducks **only the vocal** over each word
while the music keeps playing. That is a real radio edit — not a bleep, and not a hole in
the track.

Review the suggested censors on the waveform and transcript. Listen to the clean
version before exporting, especially around quiet ad-libs or overlapping voices.

---

## Install

1. Download the `.dmg` from the download page.
2. Open it and drag **TrackCleaner** to your Applications folder.
3. Launch it from Applications.

The app and disk image are signed and notarized. If macOS warns you about
the download, stop and check with your team lead.

**You need:** an Apple Silicon Mac (M1 or newer), macOS 26.2 or later, and about 5 GB of free
space for the audio models.

## Activate

TrackCleaner asks for an **activation key** the first time you open it. Paste in the key you
were sent and it unlocks. Until then it will not process anything.

If you do not have a key, ask your team lead. Keys are issued per person and some carry an
expiry date; if yours stops working, ask for a new one.

## First launch

After activating, the first launch needs an internet connection and takes a few minutes.
TrackCleaner is downloading the models it uses to hear the vocals — a "Getting ready" screen
shows real progress, including how much has downloaded. This happens once.

Once your models are downloaded, you can process audio offline. Lyrics lookup,
update checks and optional AI review use an internet connection.

---

## Clean a song

### 1. Add songs

Drop songs on the upload area or click **Choose audio files**. You can add more files
or use **×** to remove one before clicking **Add to queue**. Songs process one at a time.
You can review the first song while the rest finish.

Choose the settings for this batch before adding it to the queue.

- **Sensitivity** controls the word list. Choose **Radio safe** for broader coverage.
- **Analysis** sets the balance between speed and accuracy. Start with **Accurate**.
- **Language** should match the vocals. Spanish also enables the Spanish word list.

Accepted formats and the file-size limit are shown on the drop zone itself.

Each queued song shows its stage and elapsed time. The **✕** on a row removes it — from the
queue if it has not started, or cancels it if it is already running.

### 2. Review

When a song is ready, open it. You get the waveform on top and the transcript below.

**The transcript is the editing surface.** Every word the app heard is there:

- **Click an uncensored word** to censor it.
- **Click a censor** to select it and see its details on the right.
- Censors are underlined and tinted — red for profanity, amber for a low-confidence match,
  violet for a word only a later listen caught. Violet ones are the most worth
  double-checking.

The word being sung lights up as the song plays, and the transcript scrolls to follow it.

**The panel on the right** shows the selected censor and lets you:

- turn it **off** without deleting it,
- **nudge** its start or end if it clips the word or catches too much,
- change **how it sounds** — duck to the instrumental (the default), reverse, or silence,
- switch on **aggressive**, which strips more of the backing when an ad-lib bleeds through.
  It sounds thinner, so use it only where you need it,
- **delete** it.

You can also right-click a censor on the waveform for the same controls.

**Drawing your own censor.** Click **✏️ Add region** on the waveform toolbar (or hold Shift
or Alt) and drag across the part you want muted — useful for an ad-lib the transcript
missed. Drawing switches itself off after one region, so the waveform goes straight back to
scrubbing.

**Worth a listen.** Click **Next spot** or press **L** to hear the next unchecked
spot. The list includes possible missed words, censors where different listens
disagreed, and stretches with unclear or missing words. Choose **Original** to
hear what was sung and **Clean** to check the result.

Tick the box beside a spot when you finish checking it. **C** checks or unchecks
the last spot you played. Leave a spot unchecked to come back to it. Playing a spot
never checks it off. Checking a box leaves the audio and the song’s reviewed status
unchanged. For published lyrics without timestamps, listen through the song.

If a song comes back saying **no words were transcribed**, treat that as a failure, not as a
clean song. Add it again, and if it happens twice, say so — something is wrong.

### 3. Listen to the result

Playback starts in **Clean** mode. Press **P** to switch between the original and
the clean version. Use the arrows beside **Lyrics** to step through censors.
Press **R** to replay the selected censor with a little audio on either side.

### 4. Export

Type a name in **Save as** if you want something other than the default, then export. You
choose where it saves.

Mark a song **reviewed** when you are happy with it. Exporting alone does not mark it
reviewed, and changing a censor clears the mark so you can check the new result.
An “Export ready” message means the file is rendered; complete the save dialog to save it.
Once several are marked, **Export all
reviewed** renders them and gives you one zip.

---

## Keyboard shortcuts

Press **?** in the app for this list at any time.

| Key | Action |
|---|---|
| `Space` | play / pause |
| `J` / `K` | jump to the next / previous censor |
| `L` | play the next unchecked spot |
| `C` | check or uncheck the last spot you played |
| `E` | turn the selected censor off or on |
| `R` | audition the selected censor |
| `[` / `]` | nudge the selected censor's edges |
| `←` / `→` | seek 1 second (hold Shift for 5) |
| `P` | switch between the original and the clean version |
| `F` | fit the whole song in the waveform |
| `N` | next song you have not reviewed |
| `⌘Z` | undo |
| `?` | show this list |

---

## Settings

Open **⚙ Settings** in the top right. Changes apply to songs you process afterward.

- **Custom censor words** lets you add slang that the built-in lists miss.
- **Never censor these words** exempts words your station allows.
- **Spanish detection** lets you choose which categories to censor automatically.
  Other categories can still appear under “worth a listen.”
- **Extra listen** uses a second speech model to catch words the main listen misses.
  It is off by default. The first time you use it, allow about 6 GB for the additional
  download. Confirm censors marked **◆ extra** by ear.
- **AI review** is optional. To enable it, enter your own Anthropic API key in Settings,
  save it and turn on AI review. TrackCleaner stores the key in your Mac’s Keychain.
  Anthropic bills your account for usage. Suggestions go into “worth a listen.”
  You decide whether to apply a censor.

---

## Good to know

- **Nothing is destructive.** Your original file is never modified. Every export is rendered
  fresh from it, so you can re-export as many times as you like.
- **Only the censored moments are touched.** Audio outside a censor is the untouched
  original.
- **One song at a time, on purpose.** The queue processes serially so the audio models do
  not fight each other for memory. A stack of songs takes as long as the sum of its parts.
- **If a censor sounds like only drums and bass**, aggressive is switched on for it — turn it
  off in the panel on the right.
- **Audio stays on your Mac.** If you enable AI review, TrackCleaner sends Anthropic
  the song filename, language, timed transcript, censor marks, available lyrics and
  up to 200 entries from your never-censor list. You can turn AI review off in Settings.
