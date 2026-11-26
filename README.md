# Hi, I'm Shreyansh

I'm 15, in Class 11, and I build software to understand how it works.

I usually make a first version, see what breaks, work out why, and try to make the next one better. A lot of my work ends up being about the same thing: what a program should do when something goes wrong.

| Project | What it is | Status |
|---|---|---|
| **[Universal Weather API](#universal-weather-api)** (main project) | One self-hosted API in front of many weather providers | Ready to run yourself |
| **[Aegis](#aegis)** | A Windows content blocker that helps you keep your own limits | In development |
| [Aegis Database](#aegis-database) | A signed domain blocklist I made for Aegis | Released; its list source is now archived |
| **[ARGUS](#argus)** | A Minecraft bot that takes goals as commands | In development |
| [Smaller projects](#smaller-projects) | OpenCompute and Creeper Runner | One abandoned, one small game |

---

## Universal Weather API

`Go` · [code](https://github.com/SP2502/Universal-Weather-API) · [website](https://universalweather.vercel.app/) · [quickstart](https://github.com/SP2502/Universal-Weather-API/blob/main/docs/quickstart.md) · [API reference](https://github.com/SP2502/Universal-Weather-API/blob/main/docs/api-reference.md)

Weather providers have different formats, limits and rules, and they fail in different ways. My idea is that an app shouldn't have to care which one is underneath.

Universal Weather API (UWA) is a gateway you run yourself. You add your own provider accounts, and your app talks to one API.

### What you can ask for

| Endpoint | Data | Providers |
|---|---|---|
| `/v1/weather` | Current weather | OpenWeather, WeatherAPI |
| `/v1/forecast` and `/v1/forecast/daily` | Forecast and daily summaries | Open-Meteo, MET Norway |
| `/v1/geocode` | Place search, both directions | LocationIQ, Geoapify, Open-Meteo |
| `/v1/astronomy` | Astronomy data | Sunrise-Sunset |
| `/v1/datasets` | Several of these in one request | Same as above |

A provider only gets used if you configure it and its rules allow that request. There is also code for air quality, history, marine data, alerts, and regional providers for Germany and the US. These are experimental and [switched off by default](https://github.com/SP2502/Universal-Weather-API/blob/main/cmd/gateway/release_profile.go).

### What happens to a request

```text
your app
  → check its key and permission
  → look for a saved answer
  → remove providers that aren't allowed to answer this
  → try the rest in order
  → check the reply and convert it to one format
  → return it, saying which provider it came from
```

A shortened example of the format (not live data):

```json
{
  "data": {
    "schema_version": "weather.v1",
    "temperature": { "value": 25.5, "unit": "celsius" },
    "condition": "partly_cloudy",
    "observed_at": "2026-01-01T12:00:00Z"
  },
  "meta": { "provider": "openweather", "cached": false, "fallback": false }
}
```

### When things go wrong

This is most of the project.

| Problem | What UWA does |
|---|---|
| A provider is slow | Each try has a time limit, and some time is kept back for the next provider |
| A provider says "too many requests" | Doesn't retry it. Moves to the next one |
| A provider fails 5 times in a row | Skips it for a few seconds, then lets one test request through |
| The reply is "200 OK" but wrong | Counts it as a failure. For example: a reading over 2 hours old, an impossible temperature, or a location too far from the one asked for |
| Many users ask for the same thing at once | They share one request to the provider |
| Every provider fails | May return a recent saved answer, marked as stale. Otherwise returns a clear error |
| The key database is unreachable | Refuses the request instead of letting it through |

A current-weather lookup gets at most four provider tries in total, so a bad day at one provider can't turn into an endless loop of calls.

### Choices I made

- **Fixed rules, no AI.** In the default setup, providers are tried in a set priority order, and unhealthy ones are skipped. Recent failures only reorder providers with the same priority, so you can work out why one was picked. (An [older design note](https://github.com/SP2502/Universal-Weather-API/blob/main/adr/ADR-0009-intelligent-provider-routing.md) describes weighted scoring. The default doesn't use it.)
- **Missing is not zero.** If a provider leaves out humidity, the field stays empty. It never becomes 0%.
- **Don't guess locations.** Coordinates are used as given. With strict place lookup turned on, an unclear place name returns an error instead of picking one.
- **Count every call.** Retries and fallbacks use your provider quota too, so each attempt is checked against your limit.
- **Saved answers still follow the rules.** A cached reply is validated again before it is sent.
- **Few dependencies.** The only outside Go library is the PostgreSQL driver. Parts like the Redis client are written inside the project.

### Two fixes from provider testing

- When MET Norway sent no cache headers, UWA would ask again after 5 minutes. Their guidance is three hours, so [that is now the wait](https://github.com/SP2502/Universal-Weather-API/commit/650c9b5).
- US weather alerts could take longer than the old time limits allowed. The provider timeout went [from 6 to 30 seconds](https://github.com/SP2502/Universal-Weather-API/commit/ac00c24) (an experimental route).

### Try it

You need Go 1.27.4 or newer and your own OpenWeather key.

```bash
git clone https://github.com/SP2502/Universal-Weather-API
cd Universal-Weather-API
export APP_DEV_CLIENT_KEY="$(openssl rand -hex 32)"
export OPENWEATHER_API_KEY='<your OpenWeather key>'
echo "$APP_DEV_CLIENT_KEY"   # the key your app will send
go run ./cmd/gateway
```

Then, from a second terminal:

```bash
curl -H "X-API-Key: <the key printed above>" \
  "http://127.0.0.1:8080/v1/weather?lat=51.5074&lon=-0.1278"
```

This is a local development setup. If it says no provider is available, check the [provider guide](https://github.com/SP2502/Universal-Weather-API/blob/main/docs/provider-guide.md). Windows PowerShell steps are in the [quickstart](https://github.com/SP2502/Universal-Weather-API/blob/main/docs/quickstart.md).

### Where it is now

**Ready to run yourself.** The release is [`v0.1.0-preview.1`](https://github.com/SP2502/Universal-Weather-API/releases/tag/v0.1.0-preview.1). [GitHub Actions](https://github.com/SP2502/Universal-Weather-API/actions) runs the tests with Go's race detector, plus vulnerability scans. It has also passed local tests with real PostgreSQL and Redis, live requests to selected providers, Docker, and Windows and Ubuntu services.

Before you rely on it:

- I haven't run it as a public production service yet. The [release status](https://github.com/SP2502/Universal-Weather-API/blob/main/docs/release-status.md) lists what to check first.
- It can reject a reply that is clearly broken, but it can't tell whether believable weather is actually correct.
- Request limiting is per IP address, not per user key.
- Circuit breakers (the "skip a failing provider" part) live in each gateway's memory. Several copies don't share them.
- Each provider has its own terms. The MIT license covers my code, not their data.

---

## Aegis

`Flutter` · `Go` · `Windows` · app code not public yet

> A setting you choose when you're thinking clearly should still be there when you're tempted to undo it.

Aegis is a Windows content blocker and digital accountability app. It combines adult-site filtering and SafeSearch with optional safeguards that make it harder to turn protection off on impulse. You choose the limit, and you can keep it private or share it with someone you trust.

### Commitment Guard

Blocking a site is one part. The other is what happens when the person who set the block wants it gone.

| Mode | To change protected settings or uninstall |
|---|---|
| **Self-Commitment** | You set a cooldown during setup. A request has to wait it out, which gives you time to reconsider |
| **Partner-Assisted** | A friend, partner or family member sets a passcode. They approve the change with it |
| **Standard Protection** | No cooldown and no partner passcode. Just content filtering |

The Guard is designed to cover both the desktop app and the uninstall flow. Switching out of a commitment mode has the same price: finish the cooldown, or get your partner's approval.

### What it protects

- **Adult-site blocking.** A DNS resolver on your own computer blocks listed domains, across apps that use Windows DNS.
- **Enforced SafeSearch.** Turns on the strict filter of supported search engines to reduce explicit results.
- **Signed content updates.** The service can verify that a blocklist update is authentic before accepting it.
- **System Health.** Shows the state of the background service, DNS resolver, content database and network adapter, so you can see whether protection is actually on.

```text
an app looks up a website
  → Windows DNS
  → Aegis resolver on your computer
       on the block list?  → blocked
       otherwise           → normal answer
```

### How it's built

```text
Flutter desktop app + installer
          ↕  local Windows IPC
Go background service
   ├─ DNS filtering
   ├─ content updates
   └─ Commitment Guard decisions
```

The service makes the Guard decisions, and the desktop app talks to it over local Windows IPC. Because filtering means changing network settings, the Windows setup code saves the original settings first, so they can be restored when protection is removed.

### Where it is now

In active development. I'm working toward a Windows setup that:

- turns protection on automatically
- keeps your commitment through repairs and updates
- makes filtering status easy to check

Device-wide filtering, browser behaviour, and the full flow from install to uninstall are still being validated on Windows.

### Aegis Database

`Go` · [code](https://github.com/SP2502/Aegis_Database) · [latest release](https://github.com/SP2502/Aegis_Database/releases/latest) · [file format](https://github.com/SP2502/Aegis_Database/blob/main/docs/DATA_FORMAT.md)

This is the public part: the blocklist I made for Aegis. It answers one question on your own computer: **is this domain on a list, and which kind?**

It combines four lists from the [Block List Project](https://github.com/blocklistproject/Lists):

| Category | Domains |
|---|---:|
| Adult | 953,166 |
| Gambling | 278,856 |
| Malware | 2,655,495 |
| Phishing | 190,191 |
| **Unique total** | **4,045,132** |

<sub>Counts from the build on 12 October 2026. A domain on two lists is stored once, so the rows add up to more than the total.</sub>

**How a release is made**

```text
download the lists
  → check each list's title, format and license
  → clean the domain names and merge duplicates
  → run safety checks
  → write a sorted file, compress it, sign it
  → upload as a draft, download it again, verify, publish
```

GitHub Actions is scheduled to run this on the 1st of every month and publishes only if the rules changed.

**Choices in the design**

- **Compact lookups.** Domains are kept in one sorted block. A lookup searches for the name, then each parent domain. I compared this with a trie on 1 million made-up domains: the trie was about 3× faster at lookups, but the sorted version used less than half the memory and loaded about 4× faster. ([method](https://github.com/SP2502/Aegis_Database/blob/main/docs/PERFORMANCE.md))
- **Stop when unsure.** A failed download, a changed license line, a count that moves more than 35%, or a site like `wikipedia.org` appearing on a list stops the build. The old release stays.
- **Verify before use.** The release manifest is signed, file hashes are checked, and the updater refuses older versions.

**Limits**

- **The source has stopped.** The Block List Project [archived its repository](https://github.com/blocklistproject/Lists) on 27 October 2026, and these four lists last changed in July. The pipeline still works, but it won't get new domains unless the sources are replaced.
- The current lists match exact names only, so a new subdomain can slip through.
- Safety checks catch accidents, not every wrong entry.
- The loaded file takes about 114 MB of memory, which is a lot for a phone.
- The public key for checking signatures isn't published yet, so others can't verify a release themselves.

**Other uses:** the format doesn't depend on Aegis, so a DNS filter, router, extension or research script could read it. In Go, using [`pkg/dataset`](https://github.com/SP2502/Aegis_Database/tree/main/pkg/dataset):

```go
// raw is the unzipped release file. Verify the signed manifest first.
r, err := dataset.Open(raw)
if err != nil {
    log.Fatal(err)
}
mask, err := r.Lookup("example.com") // 1 adult, 2 gambling, 4 malware, 8 phishing
```

---

## ARGUS

`JavaScript` · `Node.js` · `Mineflayer` · [code](https://github.com/SP2502/argus-minecraft-bot) · [website](https://argus-website-nu.vercel.app/)

I started ARGUS to see how far I could take Minecraft automation. Walking somewhere is one problem. Deciding what to carry, what to do when the path is blocked, and how to react to lava or a mob is a much bigger one.

The idea is to give the bot a goal, such as *"mine 64 diamonds"*, instead of every step. Commands come from game chat, a web dashboard or a REST API.

```text
command → permission check → understand it → plan → task queue → skill → Minecraft
```

It uses no AI model. Commands are read with spelling correction and phrase matching, and the planning is ordinary code.

### Planning before acting

Asking for diamonds is easy. Having the right pickaxe is the real problem. For a `mine` or `craft` command, ARGUS checks the inventory and [works out the missing steps](https://github.com/SP2502/argus-minecraft-bot/blob/main/src/shared/services/goal-planner.service.js). Starting with nothing, "mine diamonds" is planned roughly like this:

```text
gather wood → wooden pickaxe → mine cobblestone → stone pickaxe → furnace
  → mine iron → smelt it → iron pickaxe → mine diamonds
```

### Running more than one job

Every job becomes a task in a [scheduler](https://github.com/SP2502/argus-minecraft-bot/blob/main/src/core/TaskManager.js):

- **Priorities.** Emergencies rank highest, and combat outranks normal work like mining and farming. A more urgent task can interrupt a running one.
- **Locks.** A task claims everything it needs, such as movement and inventory, all at once or not at all. Two tasks don't fight over the bot.
- **Order.** A step waits until the steps it depends on have succeeded.
- **Time limits.** Long jobs get 3 minutes by default and short ones 1 minute. A failed task is retried up to two times.

### Skills

| Skill | What it's built to do |
|---|---|
| Navigation | Travel, follow players, go home, notice when it's stuck |
| Mining | Refuse to start without a pickaxe or, below ground level zero, a water bucket. Never dig straight up or down. Deal with a full inventory |
| Farming | Harvest only grown crops, replant, keep 16 seeds back |
| Forestry | Cut and replant trees, leaving player-built logs and trees near base alone |
| Combat | Fight, guard or patrol, protect allies, retreat when health is low |
| Building | Check materials and build from templates |
| Crafting and storage | Craft and smelt items, find them, sort and index chests |

### Keeping control

A bot that can do more can also do more damage, so commands go through checks:

- Permission levels, from owner down to guest
- A confirmation step for risky commands, such as dropping all items, attacking a player or shutting down
- A limit of 10 commands a minute for everyone except the owner
- A web dashboard showing tasks, inventory, health, nearby surroundings and logs

### What broke, and what is still weak

- **Fixed:** some commands replied "success" without doing anything. Now a command with no handler says it isn't implemented yet.
- **Weak:** an interrupted task goes back into the queue, but [skills don't get their saved progress back](https://github.com/SP2502/argus-minecraft-bot/blob/main/src/core/TaskManager.js), so counting can start from zero.
- **Weak:** cancelling a task frees its locks without waiting for the skill to actually stop.
- **Missing:** some inventory and saved-location commands.

**Status:** not finished. My [readiness table](https://github.com/SP2502/argus-minecraft-bot/blob/main/docs/FEATURE_READINESS.md) marks permissions and the dashboard as ready. The in-game skills above still need testing in a live world.

---

## Smaller projects

### OpenCompute (abandoned)

`Python` · [code](https://github.com/SP2502/OpenCompute)

An experiment in joining small tools into AI workflows, using a model only where needed. It plans a goal, runs research, file and web-request tools, and checks the result. I stopped at milestone 2 of 7, and it isn't maintained.

### Creeper Runner

`HTML` · `CSS` · `JavaScript` · [play](https://sp2502.github.io/MINCRAFT-RUNNER-WIX/) · [code](https://github.com/SP2502/MINCRAFT-RUNNER-WIX)

A small Minecraft-style endless runner I made out of curiosity, to try game logic and animation. No game engine, just HTML Canvas. Reach 200 to win.

---

## Questions I keep running into

- When should a program stop instead of guessing?
- How do you know that data you downloaded is still good?
- How much should one simple interface hide?

## Outside code

I fly drones and want to work in the drone industry one day. I also play badminton.

[Website](https://sp2502.github.io/Me/) · [shreyansh.2502@outlook.com](mailto:shreyansh.2502@outlook.com)
