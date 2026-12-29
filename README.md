# Areff knowledge

Signed knowledge packs for [Areff](https://github.com/three-laws-labs), Three Laws Labs' personal security assistant. Areff downloads these files to stay current on how to protect the things people rely on, without an app update.

## Packs

| Pack | What it defines | Version |
| --- | --- | --- |
| [`packs/mac-baseline.json`](packs/mac-baseline.json) | The strongest-protection settings for a Mac: firewall and stealth mode, automatic updates, FileVault, Gatekeeper, System Integrity Protection, screen lock, automatic login, the guest account, remote access and sharing, AirDrop and Time Machine, apps with sensitive permissions, what starts on its own, device management, and where everyday settings are in System Settings | 14 |
| [`packs/email-notices.json`](packs/email-notices.json) | Kinds of email worth a look, recognized by sender and subject only, and what to do about each. Kinds so far: notices that a key or token is expiring (advice: keyless sign-in for automated jobs), emails with sensitive details: balances and statements, and patient portal notices, mailing lists (found from Mail's own unsubscribe flags; one-click unsubscribe for senders you choose), and old accounts with no email in years (close or secure them, money and ID ones first) | 5 |
| [`packs/account-help.json`](packs/account-help.json) | Help through a hacked or breached account, one step at a time: change the password, sign out everywhere else, check recovery details, turn on a passkey or 2-step, check inbox forwarding and filters, remove connected apps, then the accounts that reset through it. Links to Google, Apple, Microsoft and Yahoo's own pages, and US credit freeze and identity theft steps. Mail-only sending domains open the service's real website. A breach notice sent as list mail (like a newsletter) counts only with a company's notice wording, so an article about someone else's breach doesn't | 3 |

Each Mac setting names the Foundation control it implements (MAC-01 to MAC-08), how Areff reads it, which states count as protected, the steps for doing it yourself, and the change Areff can offer to make.

## How Areff uses a pack

- **Signed.** Every pack is signed with Ed25519 over its exact bytes. The signature is `<pack>.sig`. Areff trusts only the public keys built into the app ([`keys/`](keys/) has the current one), so a changed or unsigned pack is ignored.
- **Never older.** Areff keeps the newest pack whose signature checks out: the one that shipped with the app or one downloaded from here. A pack with a lower `version` never replaces a newer one.
- **Can't grant new abilities.** A pack chooses wording, targets and steps, and may *name* a change Areff can make (for example `mac-firewall-on`). The commands themselves live in Areff's signed code. A pack can't add a command, read anything Areff doesn't already read, or change a setting without the person's approval.
- **Nothing about you is sent.** Areff downloads the file the same way a browser would. GitHub sees that a copy of Areff asked for it, nothing more.

## Changing a pack

1. Edit the JSON and increase `version` by one.
2. Sign it on the Mac that holds the signing key: `areff-pack sign packs/mac-baseline.json` (from the Areff app's source).
3. Open a pull request. A founder reviews and merges; Areff picks up the new version within a few hours.

The signing key never leaves its Mac's keychain. To rotate it, a new public key ships in the app first, then packs are signed with it.
