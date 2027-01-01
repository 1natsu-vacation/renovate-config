## Usage

```json5
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>1natsu-vacation/renovate-config:default.json5"
  ],
  // example: if you need negate　some default presets
  "ignorePresets": [
    ":automergeStableNonMajor",
    "group:allNonMajor",
    "docker:pinDigests"
  ],
  // example: if you need negate some specific rules
  "packageRules": [
    {
      "matchPackageNames": ["react", "react-dom"],
      "automerge": false
    }
  ]
}
```

### Validate config

```bash
npx --package renovate -- renovate-config-validator --no-global path/to/config.json5
```

### Print resolved config

```bash
LOG_FORMAT=json npx --package renovate renovate \
  --platform=local \
  --dry-run=extract \
  --repository-cache=reset \
  --print-config \
  | jq 'select(.msg? | test("resolved config"; "i")) | .config' > resolved-config.json
```
