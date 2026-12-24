# Godbox

A small god game in browser. You are a god of little round creatures called glims, they live on their own: eat, build huts, pray, fight and die. You talk to them from the sky, bless them, hit them with lightning or send rain, and they decide by themselves if they will listen or not.

Everything is in one file `Godbox.html`.

## This project is AI-assisted. No sane human would ever write something like this by hadn :)

## how to run?

Open `Godbox.html` in Firefox or Chrome. thats it, no install.

## modes

- Singleplayer - just your tribe.
- With AI - you vs 1-3 computer gods. They are just algorithms, no AI model and nothing online.
- Same PC - 2-4 people on one computer taking turns, you can add AI rivals too.
- Online or LAN - everyone on their own PC. Find random opponents or play with friends using a code.

In multiplayer you pick how many players, how many AI rivals and teams (everyone alone, all of you vs AI or 2v2). Max 4 tribes.

## How to play

Type to your tribe in the box, or click one glim to talk only toit. They understand only english keywords:

| you type | they do |
|---|---|
| `build a hut`, `shelter` | build |
| `gather berries`, `farm` | get food |
| `chop wood` | cut trees |
| `make a campfire`, `warm up` | light a fire |
| `share`, `feed` | share food |
| `pray`, `worship` | pray |
| `sleep`, `rest` | sleep |
| `go have babies`, `multiply` | make kids |
| `attack the enemy`, `war` | war |
| `peace`, `stop` | calm down |
| `good`, `bravo` / `no`, `bad` | praise / scold |

Miracles cost faith, you get it every morning and whenthey pray:

| miracle | faith |
|---|---|
| bless one | 12 |
| bless all | 30 |
| smite | 15 |
| rain | 20 |
| commandment | 30 (max 3) |

## online with friends

1. Host clicks `Host with a code`, friend clicks `Join with a code`.
2. Host makes an invite code and sends it to friend (discord, mail, whatever).
3. Friend pastes it, makes a reply code and sends it back.
4. Host pastes the reply, clicks Connect and thenStart.

If on LAN it hangs on connecting, type the host IP in the box at top (`ip addr` on linux, `ipconfig` on windows) and make a new code. Some networks (school, work, phone hotspot) just block it, nothing to do there.

Random opponents go through public MQTT servers (EMQX and HiveMQ). The codes are encrypted so nobody there sees your IP, only your tribe name.

## hint

Game saves itself every 5 sec, there is only one save so a new game deletes theold world. Online and LAN games dont save.

## for devs

- no libraries, every glim has a small neural net (20-16-14) that learns while you play
- AI gods are `aiGod()` and `aiLaws()`
- tests: put `#test`, `#testsingle` or `#testdumb` in the url and look in console
- save is in localStorage `godbox-v2`

## known problems

- english only
- "stop" or "no" anywhere in a sentence means peace or scolding, even if you didnt mean it
