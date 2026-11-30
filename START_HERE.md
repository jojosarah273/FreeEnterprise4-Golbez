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

- SHA-1: `806571d6389d3f1268b198c5c258691e1cb28a29`
- SHA-256: `0a046a21b01e2647e19489da737b87dcaea36edb239953a94efc720691646699`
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
