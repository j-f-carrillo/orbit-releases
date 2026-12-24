# Plugins

A plugin is a folder in `plugins` next to `config.toml`, holding a `plugin.toml`:

```toml
name = "Calculator"
description = "Shown when the keyword is typed"
keyword = "="                    # "= 2+2" sends "2+2" to the plugin
command = ["python3", "calc.py"] # runs in the plugin's folder
enabled = true
```

Orbit starts the program when it is first used and keeps it running. For each
change of the text it writes one line to the program's standard input:

```json
{"id": 7, "query": "2+2"}
```

The program answers with one line on standard output, repeating the `id`:

```json
{"id": 7, "results": [{"title": "4", "subtitle": "Enter copies it", "icon": "", "action": {"copy": "4"}}]}
```

`icon` is an image file in the plugin's folder, a full path, or an icon name on
Linux. `action` is one of:

| Action | Effect |
|---|---|
| `{"open": "path or URL"}` | Open it |
| `{"run": ["program", "argument"]}` | Run a program, without a shell |
| `{"copy": "text"}` | Copy text |
| `{"query": "text"}` | Put text in the search box |

A plugin has 5 seconds to answer. If it exits, it is restarted on the next use.
Standard error goes to Orbit's log. `orbit plugins` lists plugins and problems.

Plugins are ordinary programs with your permissions. Only install ones you trust.
