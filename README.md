# Songcode for Claude

Work on your own songs with Claude beside you in the Songcode Studio.

A Songcode song is plain text in Ode, a notation you write by hand: a stem for each instrument, an arrangement and a mix. With this plugin, Claude reads the songs in your account, checks them line by line, makes the exact edits you name, moves your sections around and exports the result.

Keep the Studio open and you see it work. Claude's name sits on the stem or the lines it's reading, a note says what each change is for, and you can undo each one there. It sees what you've selected too, so you can say "this part".

It works on music you already have. It has no tool that composes a song from a description, and it returns no audio.

## What you can ask

- "Check this song and explain the error on line 48."
- "Turn the bass down 3 dB and take the clap out of verse 2."
- "Repeat the last chorus and make the outro 4 bars."
- "Copy this draft and try it at 96 BPM."
- "Export it as MIDI."

## What's in the plugin

- **Songcode Studio Helper** (`https://studio.songco.de/mcp/helper`), a connector with 15 tools for reading, checking, editing, arranging and exporting your songs. You sign in with your Songcode account the first time Claude uses it.
- **The `studio-helper` skill**, which tells Claude how to work on a song that belongs to you: read first, change only what you named, show you where.
- **The `ode` skill**, which tells Claude how the notation is laid out, what most errors come down to, and where to look up a rule in the Songcode docs.

## Install

In Claude, add [Songcode](https://claude.ai/plugins/id/de04efcf-b75f-4fb9-9be2-9f8abe2dbcbb%40anthropic-plugin-directory?via=directory) from the plugin directory. In Claude Code:

```
/plugin marketplace add Songcode-Dev/songcode-plugin-claude
/plugin install songcode@songcode
```

## Accounts

You need a Songcode account (https://studio.songco.de). It's free, and every tool in this plugin works on it. Some sounds come with a Songcode plan.

## What it can change

Your private drafts. An edit saves over the draft right away, and it can remove a stem or a section when that's the edit. With the song open in the Studio you can undo each change there. Otherwise there's no undo, so ask for a copy first. It has no tool to publish, to delete a song or to change your public page. A published song keeps its published version until you publish again yourself.

## Privacy and support

- Privacy: https://songco.de/privacy#connections
- Terms: https://songco.de/terms
- Docs: https://docs.songco.de/developers/studio-helper/
- Support: hello@songco.de
