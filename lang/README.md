# Translating DT ModCrew

Every language of DT ModCrew has its file in this folder. When you pick a language in DT ModCrew (bottom left of the window), it downloads that language's file from here and keeps it. It checks for a newer file each time it starts, so a merged change reaches everyone at their next start, with no new release.

English and French are also built into DT ModCrew: they work even offline, and for those two the built-in text is used for any line missing here.

## Files

- `index.json`: the list of languages shown in DT ModCrew (code and name).
- `en.json`, `fr.json`, `ru.json`, ...: one file per language.
- `template.json`: every text of the app, with an empty translation. Start from it for a new language.

A language file looks like this:

```json
{
 "language": "ru",
 "name": "Русский",
 "strings": {
  "Update all": "Обновить всё",
  "Installing %s…": "Установка %s…"
 }
}
```

On the left, the English text (don't change it). On the right, your translation.

## Rules

- Keep every `%s`, `%d` and `%%` exactly as they are, in the same order. They are filled in by the app (a mod name, a number...). If a translation doesn't keep them, DT ModCrew ignores that line and shows the English text instead.
- Keep `\n` (line breaks) where they are.
- Keep the spaces at the start or end of a text: some texts are glued to others.
- Leave mod names, file names, folder names and setting keys as they are (`mod.toml`, `version.dll`, `mod_configs`, `Mod Loader`, `Nexus`...).
- An empty translation (`""`) is shown in English, so a partial translation already works.

## Suggesting a change

1. Open the language file on GitHub and click the pencil icon (Edit).
2. Make your changes, then click "Propose changes" and open a pull request.

For a new language, copy `template.json` to `<code>.json` (for example `de.json`), fill in `language`, `name` and the translations, and add the language to `index.json` in the same pull request.

Once the pull request is merged, DT ModCrew picks up the change at its next start (GitHub may take up to 5 minutes to serve the new file).

By opening a pull request, you agree that your translation can be included in DT ModCrew and shared with its users.

Thank you for helping!
