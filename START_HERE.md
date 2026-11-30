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

- SHA-1: `1942922c8800a86c1256658860af1652b1ea4f07`
- SHA-256: `f0a09f90fcc8bc186e4edb0e5e489a5d0c2e61e3af1a3f7851eb2809afd5fa23`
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
