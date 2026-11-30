# START HERE

Golbez fork of FreeEnterprise4.

## Read

1. `README.md` — setup, build, local web UI.
2. `GOLBEZ_LOCKED_SPEC.md` — authoritative locked graphics/data rules.
3. `ROADMAP.md` — remaining randomizer naming cleanup.
4. `LOCAL_WEBUI.md` — local flag tester.
5. `END_USER_APP_OPTIONS.md` — options for a small end-user app.

## Canonical build

`golbez_exact_playable.sfc`

- SHA-1: `ed0df8410944521947e4c3ef9f87ef387930dd15`
- SHA-256: `cad902ad90aa987dc69ea8dae5955083aee81e3011d6c6b44f6928c4afbd52e5`
- Quickstart, playable Golbez.

## Verify

```sh
python3 verify_golbez_lock.py
python3 verify_golbez_lock.py path/to/generated.sfc
```

Generation fails if a locked region changes.

## Local web UI

```sh
python3 local_webui.py
# http://127.0.0.1:8099/make
```
