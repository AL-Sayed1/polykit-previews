# PolyKit Previews

Early versions of addons for [PolyKit](https://github.com/AL-Sayed1/polykit). They work, but they may still change. An addon that has proven itself moves to PolyKit's official addons: yours follows by itself, and everything it saved stays.

## Add it to PolyKit

You need PolyKit 4.4.0 or newer.

1. Open **Settings > Addons**, press **Open Addon Store**, then **Repositories** and **Add Repository**.
2. Paste `https://github.com/AL-Sayed1/polykit-previews` and press **Add Repository**.
3. Press **Get** on the addon you want to try.

Found something odd? [Tell us what happened](https://github.com/AL-Sayed1/polykit-previews/issues).

## For developers

There is no code here. `addons.json` links to the list of each addon's own repository, which builds and releases it:

- **To add an addon:** put the raw address of its `addons.json` in `repositories`. Its repository has to be public.
- **To make it official:** move that address to `official-addons.json` in the PolyKit repository, there first and then out of here.
