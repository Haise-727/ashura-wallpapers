# ashura-wallpapers

The wallpaper collection used with [Ashura](https://github.com/Haise-727/ashura): still
pictures and live (video) wallpapers, sorted by series.

The pictures are not in the repository itself. Each series is a zip in the
**[backup release](../../releases/tag/backup)**, so the repository stays small and the
zips can be downloaded as often as needed.

## Getting the wallpapers

**In a browser:** open the [backup release](../../releases/tag/backup) and download the zips
you want. Unpack them into `~/Pictures/Wallpapers` (the folders inside each zip are
already named). Live wallpapers unpack into `Live/`.

**With the script** (needs [GitHub CLI](https://cli.github.com/) signed in, and Python 3):

```sh
git clone https://github.com/Haise-727/ashura-wallpapers
cd ashura-wallpapers
./wallpapers restore                 # into ~/Pictures/Wallpapers
./wallpapers restore --to ~/somewhere
```

It downloads every zip, unpacks it and checks each file against `manifest.json`.

## Keeping it up to date (owner)

```sh
./wallpapers status     # what changed since the last backup
./wallpapers backup     # upload the series that changed, then commit the manifest
```

Only changed series are uploaded again; a replaced zip does not keep its old copy.
Zips are stored, not compressed (pictures and videos are already compressed). A series
over 1.9 GB is split into parts, since GitHub allows up to 2 GiB per release file.

`extras/` holds the small files that go with the collection: wallsong's music links and
wallfx's outline focus boxes. The songs those links point to are backed up too, as
`Music.zip`. `restore` puts all of them back where they were.

Files with `.sus.` in the name are suggestive art (nothing explicit). They sit in
their series like the rest, so you can filter or delete them by that tag:
`find ~/Pictures/Wallpapers -name '*.sus.*'`.

## Please note

Most of these pictures are game art, fan art or Steam Workshop uploads made by other
people. They are shared here for personal, non-commercial use. All credit belongs to
their artists and studios; please don't sell them or use them commercially.
