# 🎟️ TavernPass — event badges on Gno.land

Create an event, share the link, attendees claim exactly one on-chain
attendance badge each from their own wallet. No spreadsheets, no fake
check-ins, no duplicate claims.

Built for the **Gnome Tavern Hackathon** (DoraHacks). Target network:
Gno.land testnet **Onyx** (`onyx-1`).

- Realm: `gno.land/r/g1hlkc3vyxu36ggvxek88zq5jy93savy2warsd27/tavernpass`
- gnoweb: https://onyx.testnets.gno.land/r/g1hlkc3vyxu36ggvxek88zq5jy93savy2warsd27/tavernpass

## Live on Onyx ✅

Deployed 5 Dec 2026, smoke-tested end-to-end:

| Step | Tx hash | Height |
|---|---|---|
| `addpkg` deploy | `BUwv1b7T0LZTRyBQH/NLfnMjJJDNVNLAd5DLDAIkMp0=` | 1641995 |
| `CreateEvent("Gnome Tavern Demo Night", 100, sha256(code))` → id 1 | `Ej1VDYDs2mCDvgG7yunEkzItKAr0yTrUJlfSODugBKo=` | 1642009 |
| `ClaimBadge(1, code)` | `RJSJ7tIVPyicwP017Il6C07G17L5gSgL+EpVXHijGKA=` | 1642011 |

Demo event page (1/100 badges claimed, holder list live):
https://onyx.testnets.gno.land/r/g1hlkc3vyxu36ggvxek88zq5jy93savy2warsd27/tavernpass:e/1

## How it works

| Function | What it does |
|---|---|
| `CreateEvent(title, capacity, claimCodeHash)` | Register an event, returns its id. `claimCodeHash` = hex sha256 of a secret code shared only with physical attendees; `""` = open event |
| `ClaimBadge(eventID, code)` | Claim your single badge (code checked against the stored hash) |
| `CloseEvent(eventID)` | Organizer stops further claims |
| `HasBadge(eventID, addr)` | Check a badge |
| `Holders(eventID)` | Comma-joined badge holder addresses |
| `BadgeCount(addr)` | Total badges held across events |
| `Render(path)` | gnoweb gallery: `""` lists events, `e/<id>` shows one event + holders |

Safety: claims require a direct wallet call (`IsUserCall`), so nobody can
claim on someone else's behalf through a relay realm. One badge per wallet
per event, capacity enforced, only the organizer can close, and the secret
claim code is never stored on-chain — only its sha256 hash.

## Run locally

```sh
# toolchain: https://docs.gno.land/builders/quickstart/
export PATH="$HOME/.gno/bin:$PATH"
gno test -v .
gnodev .   # local chain + gnoweb at http://localhost:8888
```

## Deploy to Onyx testnet

```sh
gnokey add tavernpass-dev          # testnet-only key
# fund the g1... address at https://faucet.gno.land (Onyx)
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<g1-address>/tavernpass" -pkgdir . \
  -gas-fee 1000000ugnot -gas-wanted 20000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  tavernpass-dev
```
