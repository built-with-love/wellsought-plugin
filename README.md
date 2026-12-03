# Wellsought

**The easier way to find your best role.**

Website: [wellsought.kevinsegedi.com](https://wellsought.kevinsegedi.com)

A free Claude plugin that runs your job search with Claude and the Google apps you already use. Claude drafts, files, tracks and prepares. You find the roles, decide, apply, interview, edit and send.

Read the full article: [Wellsought: How I run my job search with AI (and what I still do myself)](https://wellsought.kevinsegedi.com/story.html)

## Two ways to use it, both free

- **The plugin** is the easiest way. It needs Claude Pro or higher, because Claude's free plan doesn't support plugins.
- **By hand** works on any Claude plan, including the free one. Follow the [step-by-step guide](https://wellsought.kevinsegedi.com/story.html#build) and [download the prompts](https://wellsought.kevinsegedi.com/wellsought-prompts.txt).

## Install the plugin

**Claude desktop app (Cowork):** open Customize, then Plugins, select Add marketplace, enter `built-with-love/wellsought-plugin`, then install Wellsought.

**Claude Code:**

```
/plugin marketplace add built-with-love/wellsought-plugin
/plugin install wellsought@wellsought
```

Then connect Gmail, Google Calendar, Google Drive, Google Docs and Google Sheets, and run `/setup`.

See [the plugin README](plugins/wellsought/README.md) for what each skill does.

## Coming from JobSearch OS?

Wellsought was called JobSearch OS until version 0.7.0, at `built-with-love/jobsearch-os`. Your settings doc, tracker and Drive folders keep working as they are. Wellsought still finds a `JobSearch OS Settings` doc and offers to rename it.

To switch, remove the old `built-with-love/jobsearch-os` marketplace in Customize, then Plugins (or `/plugin marketplace remove jobsearch-os` in Claude Code), then add `built-with-love/wellsought-plugin` and install Wellsought as above. If you set up scheduled scouts that mention JobSearch OS, they keep running; you can edit their text to say Wellsought.

## Scout notifications

Scheduled scouts send a push notification when they find new matches, but only if notifications are allowed for the Claude app. On iPhone, go to Settings, then Notifications, then Claude. On Android, go to Settings, then Apps, then Claude, then Notifications. On a computer, allow notifications for the Claude desktop app. Matches are added to the Scouted tab in your tracker either way.

## Updating

The current version is listed in `plugins/wellsought/.claude-plugin/plugin.json`.

**Claude Code:** run `/plugin marketplace update wellsought`, then update the plugin.

**Claude desktop app (Cowork):** open Customize, then Plugins, and click Update on the Wellsought marketplace.

### Not seeing the latest version?

The desktop app sometimes keeps showing the version you first installed and says you're already up to date, even after a new version is published here. This is a known issue with plugins added from a GitHub marketplace, not with this plugin. Try these in order:

1. **Remove and re-add the marketplace.** In Customize, then Plugins, remove `built-with-love/wellsought-plugin`. Quit and reopen the desktop app. Add the marketplace again and install Wellsought.
2. **Uninstall the plugin, then reinstall it** from the marketplace.
3. **Upload the plugin file directly.** Download this repository (Code, then Download ZIP), unzip it, and zip the contents of the `plugins/wellsought` folder (not the folder itself). Rename the zip to `wellsought.plugin` and upload it in Customize, then Plugins. Check the version again after you restart the app, because some people report it falling back to the old one.

If none of these work, the plugin still runs on the older version. You can follow the setup steps in the [article](https://wellsought.kevinsegedi.com/story.html) instead, or use Claude Code, which picks up updates with the command above.

## Website

The `site/` folder holds the static website at wellsought.kevinsegedi.com, ready for Cloudflare Pages or any static host.

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Share and adapt it with credit to Kevin Segedi, but not for commercial use. Please don't package and sell it. Job searching is hard enough.
