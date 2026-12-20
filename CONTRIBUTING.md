# Contributing to Knurl

Bug reports, port requests and fixes are welcome.

## Report a problem

Open an issue in the repository of the app you use. A screenshot helps, along with the theme's name, such as Knurl Poster Dark, and the app's version.

## Fix a theme

Every theme has a `build.py` that reads `palette.json` and the files in `src`.

1. Edit the files in `src`, not the built files.
2. Run `python3 build.py`. It needs only Python.
3. Try the theme in the app, in light and dark.
4. Commit the built files with your change, and add a screenshot to the pull request.

Merging releases a new version if the theme changed.

## Change a color

Colors live in the [palette](https://github.com/knurl-theme/palette), never in a theme. A color change reaches every app, so open an issue there first and say what is hard to read or tell apart.

Some things stay the same:

- Each theme's main color is used sparingly, and everything else is gray.
- Red, yellow, green and the other signal colors mean the same thing in every theme. Green is added, blue is modified, red is deleted.
- Text passes WCAG AA. The palette's build checks it.

## Suggest an app

Open a [port request](https://github.com/knurl-theme/palette/issues/new?template=port.yml). If you want to make the port yourself, say so there. The palette explains [how a theme is built](https://github.com/knurl-theme/palette#make-a-theme-for-another-app). Its pictures are [made the same way](https://github.com/knurl-theme/knurl-theme.github.io#add-an-app) as every other app's.
