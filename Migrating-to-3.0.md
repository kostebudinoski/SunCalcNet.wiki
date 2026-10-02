SunCalcNet 3.0 changes how dates go in and come out. It's a breaking release on purpose: calls whose meaning changed no longer compile, so the compiler shows you every place that needs a decision.

## Why it changed

In 2.x you passed a `DateTime` and got `DateTime` results in UTC. That left two problems:

- **Which day?** `GetSunPhases` returned the *solar* day around your instant, not your calendar day. Near midnight that could be yesterday or tomorrow (see SunCalc [#149](https://github.com/mourner/suncalc/issues/149), [#174](https://github.com/mourner/suncalc/issues/174)). `GetMoonPhase` scanned midnight to midnight in the `DateTime`'s `Kind`, usually the UTC day, which missed evening moonrises west of Greenwich ([#189](https://github.com/mourner/suncalc/issues/189)).
- **Which clock?** Results were UTC, so you had to convert every time yourself, and a `DateTime` with `Kind = Unspecified` was silently treated as the machine's local time.

In 3.0 a `DateTimeOffset` carries both the instant and the observer's offset. Sun and moon phases are for the **calendar day of that date at its own offset**, at any time of day, and every result comes back **at that same offset**.

## What you'll see when you upgrade

| 2.x code | 3.0 |
|---|---|
| `SunCalc.GetSunPhases(DateTime, …)` | **Compile error** CS0619, pointing to this page |
| `MoonCalc.GetMoonPhase(DateTime, …)` | **Compile error** CS0619, pointing to this page |
| `SunPhase.PhaseTime` is `DateTime` | Now `DateTimeOffset` |
| `MoonPhase.Rise` / `Set` / `Transit` / `LowerTransit` are `DateTime?` | Now `DateTimeOffset?` |
| `GetSunPosition`, `GetMoonPosition`, `GetMoonIllumination` take `DateTime` | Now take `DateTimeOffset`. A `DateTime` argument still compiles and gives **the same result**, since these are for an instant, not a day |

## Step 1: pass a `DateTimeOffset` for the observer's day

Pick the offset of the place you're calculating for. The time of day no longer matters: 00:01 and 23:59 give the same day.

```csharp
// 2.x
var phases = SunCalc.GetSunPhases(new DateTime(2013, 3, 5, 0, 0, 0, DateTimeKind.Utc), 50.5, 30.5);

// 3.0: 5 March in Kyiv (UTC+2); results are at +02:00
var date = new DateTimeOffset(2013, 3, 5, 12, 0, 0, TimeSpan.FromHours(2));
var phases = SunCalc.GetSunPhases(date, 50.5, 30.5);
// Sunrise: 2013-03-05 06:33:31 +02:00
```

Common starting points:

```csharp
// the observer's "today", when your app runs in their zone
var today = DateTimeOffset.Now;

// a date for a known zone, with its offset on that day
var zone = TimeZoneInfo.FindSystemTimeZoneById("Europe/Skopje");
var local = new DateTime(2026, 10, 2, 12, 0, 0);
var date = new DateTimeOffset(local, zone.GetUtcOffset(local));

// the UTC calendar day (what most 2.x GetMoonPhase callers effectively got)
var utcDay = new DateTimeOffset(2026, 10, 2, 0, 0, 0, TimeSpan.Zero);

// an existing DateTime you already know is UTC
var fromUtc = new DateTimeOffset(DateTime.SpecifyKind(existing, DateTimeKind.Utc));
```

## Step 2: use a `TimeZoneInfo` if the place has daylight saving time

A `DateTimeOffset` has one fixed offset, so on the two days a year when clocks change, events after the change would show the old offset (the instant is still right, the clock time is an hour off). The time zone overloads handle it: they cover the whole local day, 23 or 25 hours long, and give each result the zone's offset at that moment.

```csharp
var vienna = TimeZoneInfo.FindSystemTimeZoneById("Europe/Vienna");
var date = DateTimeOffset.Now; // any instant; the day is the one it falls on in Vienna

var sunPhases = SunCalc.GetSunPhases(date, 48.21, 16.37, vienna);
var sunPhasesWithAngles = SunCalc.GetSunPhases(date, 48.21, 16.37, SunPhaseAngle.Default, vienna);
var moonPhase = MoonCalc.GetMoonPhase(date, 48.21, 16.37, vienna);
```

IANA ids such as `Europe/Vienna` work on Windows, Linux and macOS with .NET 6 and later. Windows ids such as `W. Europe Standard Time` work too.

## Step 3: update code that reads the results

Results are `DateTimeOffset`, already at the observer's offset, so you can usually just display them:

```csharp
foreach (var phase in SunCalc.GetSunPhases(date, lat, lng))
{
    Console.WriteLine($"{phase.Name}: {phase.PhaseTime:HH:mm}"); // local clock time, no conversion needed
}
```

Where you need the old types:

```csharp
DateTime utc = phase.PhaseTime.UtcDateTime;          // the 2.x value
DateTime localClock = phase.PhaseTime.DateTime;      // clock time at the result's offset (Kind = Unspecified)
DateTime? moonrise = moonPhase.Rise?.UtcDateTime;
```

`SunPhase` and `MoonPhase` equality compares instants: the same moment at `+02:00` and at `+00:00` is equal.

## Things that behave differently

- **The day is now the calendar day.** For most places the events are the same as 2.x, but inputs near local midnight now give the day you asked for instead of a neighbouring one, and `GetMoonPhase` now finds moonrises late in the local evening.
- **Nadir and polar events can fall outside the calendar day.** Nadir (solar midnight) is the one before that day's solar noon, which can be just before local midnight. On polar days some twilight events may land on the neighbouring date. Compare `PhaseTime.Date` with your day if you need to filter.
- **Moon times can be missing.** A lunar day is about 24 h 50 min, so each of rise, set, transit and lower transit skips one calendar day about once a month. That's the property being `null`, as before.
- **There is no "solar day around an instant" mode any more.** If you relied on it, pass the observer's offset: the calendar day around local noon is what that mode approximated.

## Quick reference

| Goal | 3.0 call |
|---|---|
| Sun phases for a place's date | `SunCalc.GetSunPhases(new DateTimeOffset(y, m, d, 12, 0, 0, offset), lat, lng)` |
| Same, correct on DST days | `SunCalc.GetSunPhases(instant, lat, lng, timeZone)` |
| Custom angles | `SunCalc.GetSunPhases(date, lat, lng, angles[, timeZone][, height])` |
| Moon rise/set/transits | `MoonCalc.GetMoonPhase(date, lat, lng[, timeZone])` |
| Sun/moon position, illumination | unchanged; pass a `DateTimeOffset` (or a `DateTime`) instant |