# Motorlogik community definitions

Map definitions for Bosch ECU software versions that [Motorlogik](https://motorlogik.pedrobranco.pt) doesn't know yet, shared by the people who worked them out: on their own, or with the help of an AI.

**Community definitions are not checked by anyone.** Motorlogik always shows their maps as *Community · not checked*, with where each map came from and how sure its maker was. A map in the wrong place, or read with the wrong scaling, can damage an engine: compare every map with a stock file and a log before you change it.

## Share a definition

1. **From the app.** Open your read, import your definition (XDF, WinOLS KP, A2L…), and press **Share this definition**. The form opens with your read's numbers filled in; attach your definition file and say where its maps came from.
2. **With an AI.** Add the app's MCP server to Claude or another AI tool (for example `claude mcp add motorlogik-med9 -- cmd /c motorlogik-med9 mcp`). Work through your read together, then ask it to use `prepare_definition`: it writes a `.mldef.json`, checks every map against your read, and gives you the link to share it.
3. **From the command line.**
   ```
   motorlogik-med9 prepare-definition my.bin --maps maps.json --made "how I made it" --author me
   motorlogik-med9 check-definition MED9-1037386817.mldef.json my.bin
   ```
   Then open the link it prints and paste or attach the file. If you use git, a pull request adding the file to `definitions/<ECU>/` works too.

**Never share your read** (.bin / .ori): it's Bosch's software, and the part number, software number and SHA-256 in the file identify it. Don't share DAMOS, A2L or commercial definitions you have no right to share: only your own work, or work you're free to share.

## Use a definition

Download the `.mldef.json` for your software from `definitions/<ECU>/` and open it in Motorlogik like any definition (Import definition…, or `--def` on the command line). Motorlogik tells you whether it was made on the same read, the same software, or other software, in which case don't use it.

To use it in TunerPro or WinOLS, take the `definition` part out as a `.json` file and convert it with [xdfkit](https://github.com/nyetlabs/xdfkit): `xdfkit -f xdf definition.json out.xdf`.

## The format

See [SPEC.md](SPEC.md): `motorlogik-definition/1`, one JSON file per software version.

## Licence

By sharing a definition here you agree it's published under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), credited to the name you give. Definitions come with no warranty; you use them at your own risk.
