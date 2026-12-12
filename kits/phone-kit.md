# A paired phone

Let each user pair their own phone with their account, then take photos with it straight into a
record's documents, and (if you turn it on) call or text a number on the page from that phone.

## What you get

- **Pairing by QR code.** "Your phone" shows a QR code; the user scans it with the app. The code
  works once and for two minutes ("New code" makes another). A second, smaller QR code downloads
  the app. Each user has one phone: pairing a new one disconnects the old one, and Unpair (on the
  page or in the app) disconnects it at once.
- **"From phone" in Documents.** In a record's Documents, "From phone" asks the phone for a photo;
  the phone shows the request, takes the picture, and it appears in the folder that was open,
  named by the time it was taken (never replacing another file). The page shows "Waiting for your
  phone…" with Cancel. A request the phone does not answer in two minutes expires.
- **Safe by design.** The photo is checked to be a real JPEG, goes through the same virus check as
  any upload, and is stored only if the user may still change that record when it arrives. The
  phone never receives record details: only what it shows.
- **Call and text from the phone** (optional). A number on the page can be dialled on the phone,
  or opened in the phone's Messages app with a typed text. Nothing is sent until the person
  presses send on the phone. Texts are not a secure channel, and the dialog says so.

## Turning it on

Choose the **phone** record feature in `/new-module` (with **documents**). It copies the kit, adds
the `ws` and `qrcode` packages, and asks whether calls and texts are wanted. Then:

1. Build the Android app with your project's own signing key and publish it at
   `https://apps.<domain>/phone` (the app's README (`kits/phone-kit/android/README.md`);
   [User guide, chapter 7](user-guide-7-add-a-module-or-a-second-product.md#build-and-publish-the-phone-app)).
2. Install it on a phone from that address (allow "Install unknown apps" for the browser once).
3. On the page, open "Your phone" and scan the code with the app.

## The app

An Android app (8.0 and later) with your product's name, made from the kit. It pairs only with
your own address, keeps its key in the phone's secure hardware, and nothing of it is backed up.
Photos are turned upright, made at most 2048 pixels on the long side, and stripped of location
and every other hidden detail before they leave the phone. The person confirms every request on
the phone. "Available" keeps it listening while the app is closed (a notification shows it; it
turns itself off after 12 hours).

**Live connection.** The app keeps a live connection to your product, so a request arrives at
once. If that connection drops (a weak signal, another network), the app checks for requests
every 5 seconds while it is open (every 15 seconds while Available) until it is back.

## Checking it

- Pair a phone: the page shows its name and "Connected now" (or the time it was last seen).
- In a test record's Documents, open a folder, press "From phone", take the picture: it appears
  in that folder.
- Pair the same account from a second phone: the first one is disconnected.

**Not tested here:** a real phone, and a build of the app itself. The kit's tests cover the
server and the page, and the app's core (the QR check, numbers, the metadata scrub, the API
client) on a JDK.
