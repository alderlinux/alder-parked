# Alder, parked apps

Apps that were written for [Alder Linux](https://github.com/alderlinux/alder), taken out of its image and its workspace, and kept here with their git history so that they can come back.

"Parked" is a state, not a verdict. The decision and its reasons are in the [settled direction RFC](https://github.com/alderlinux/alder/blob/main/docs/rfcs/2027-01-01-settled-direction.md), under "Parked, not deleted". [PARKED.md](PARKED.md) lists what is here; while its table is empty, nothing has been moved yet.

## What this is

- One repository for every parked app.
- Each app's directories, mockups and evidence, at the paths they had in `alderlinux/alder`, with every commit that touched them. `git log --follow` works as it did there. Commit ids differ from the originals; messages, authors and dates do not.
- A record, for each app, of the commit of `alderlinux/alder` at which it last built and passed CI.

## What this is not

- **Not a buildable workspace.** There is no root `Cargo.toml`, and the shared crates the apps depend on are not here. To build an app as it was, check out the commit that `PARKED.md` names in `alderlinux/alder`.
- **Not maintained or tested.** There is no CI, and nothing here receives fixes, security fixes included. Do not ship or run it as if it did.
- **Not a place for issues or pull requests.** Issues are switched off. Anything about Alder goes to [`alderlinux/alder`](https://github.com/alderlinux/alder/issues).

Once the three moves planned in January 2027 are done (Alder Editor, Alder Monitor and the Home Backup engine), this repository is archived on GitHub, which makes it read-only. Unarchiving it is part of bringing an app back.

## How an app gets in and out

The procedure is in `alderlinux/alder`: [Parking an app](https://github.com/alderlinux/alder/blob/main/docs/parking.md).

## Licences

The same as in `alderlinux/alder`, whose licence files are copied here unchanged:

- Code: [GPL-3.0-only](LICENSE).
- Artwork (app icons and mockups): [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt).
- Symbolic icons drawn inside the mockups are from [Lucide](https://lucide.dev): [ISC, and MIT for those derived from Feather](design/assets/symbolic/LICENSE-Lucide.txt).
