**3.1.0**
* Fixed GetSunPhases on days the sun only just reaches a phase angle. A twilight or night event could come back hours or even weeks away from its angle (London Night at −9° on 22 May 2026, Berlin Night End 8 days early, Nautical Dusk at 67°N 57 days later). Such events are now omitted when the sun doesn't cross the angle, and found to within a second when it does. Also fixed the sunrise or sunset that was missing on the first and last day of the midnight sun. Results on other days are unchanged. Port of the SunCalc JS fix (https://github.com/mourner/suncalc/commit/648041e34d5e3cd3590fbcb9885ed0d786b21b1b).
    Resolves: [mourner/suncalc#191](https://github.com/mourner/suncalc/issues/191)
* Added SunPhaseExtensions.FindTime(name), which returns when a phase occurs as a DateTimeOffset?, or null when it doesn't happen that day. It replaces the FirstOrDefault(...).Name is null check, since SunPhase is a struct and a missing phase otherwise comes back with a year-1 time.

**3.0.1**
* Fixed MoonIllumination.Phase and Waxing near new and full moon: the phase was timed by right ascension and could pass 0 / 0.5 up to about 3 hours away from the real new or full moon. It is now derived from the Moon–Sun difference in ecliptic longitude, so 0, 0.25, 0.5 and 0.75 match the USNO phase times (mean 0.55 min, max 1.83 min over 148 phases from 2000 to 2050), and Waxing flips exactly at the full moon. Fraction and Angle are unchanged. Port of SunCalc JS v2.1.1 (https://github.com/mourner/suncalc/releases/tag/v2.1.1).
    Resolves: [mourner/suncalc#190](https://github.com/mourner/suncalc/issues/190)

**3.0.0**
* **Breaking:** GetSunPhases and GetMoonPhase now take a DateTimeOffset and return the observer's local calendar day at that date's own UTC offset, whatever its time of day. Every returned time comes back at the same offset, so no manual conversion is needed. Port of SunCalc JS v2.1.0 (https://github.com/mourner/suncalc/releases/tag/v2.1.0) day handling.
    Resolves: [mourner/suncalc#189](https://github.com/mourner/suncalc/issues/189), [mourner/suncalc#149](https://github.com/mourner/suncalc/issues/149), [mourner/suncalc#174](https://github.com/mourner/suncalc/issues/174)
* **Breaking:** SunPhase.PhaseTime and MoonPhase.Rise, Set, Transit and LowerTransit are now DateTimeOffset. Calls passing a DateTime to GetSunPhases or GetMoonPhase no longer compile (CS0619) and point to the migration guide: [Migrating to 3.0](https://github.com/kostebudinoski/SunCalcNet/wiki/Migrating-to-3.0).
* Added TimeZoneInfo overloads of GetSunPhases and GetMoonPhase that handle daylight saving days correctly: they cover the whole 23 or 25 hour local day and report each time at the zone's offset at that moment.
* Added moon Transit and LowerTransit (highest and lowest point of the moon) to MoonPhase, reported even when the moon is below the horizon. Port of SunCalc JS v2.1.0 (https://github.com/mourner/suncalc/releases/tag/v2.1.0).
    Resolves: [mourner/suncalc#72](https://github.com/mourner/suncalc/issues/72)
* GetMoonPhase now scans the full local day, including evening moonrises west of Greenwich that the UTC-day scan used to miss.
* GetSunPosition, GetMoonPosition and GetMoonIllumination now take a DateTimeOffset; existing DateTime arguments still compile and give the same results.
* Added the Sky Almanac demo, a Blazor WebAssembly sample that runs the library in the browser: https://kostebudinoski.dev/SunCalcNet/

**2.0.1**
* Fixed GetMoonPhase reporting AlwaysDown on days the moon never sets: the no-crossing flag is now decided from the highest moon height sampled over the whole day. Port of SunCalc JS v2.0.1 (https://github.com/mourner/suncalc/releases/tag/v2.0.1).
    Resolves: [mourner/suncalc#186](https://github.com/mourner/suncalc/issues/186)
* Fixed GetSunPhases returning the previous day's events for longitudes just west of the antimeridian. Sun phases now come from the local solar day containing the given date; for early-morning inputs, pass a time near local noon. Port of SunCalc JS v2.0.2 (https://github.com/mourner/suncalc/releases/tag/v2.0.2).
    Resolves: [mourner/suncalc#187](https://github.com/mourner/suncalc/issues/187)

**2.0.0**
* Ported the SunCalc JS v2.0.0 (https://github.com/mourner/suncalc/releases/tag/v2.0.0) precision rewrite - 5×–150× more accurate, matching timeanddate.com / U.S. Naval Observatory (#59 (https://github.com/kostebudinoski/SunCalcNet/issues/59)).
* Breaking: all calculated values change (they are now far more accurate); the public API, radians, and south-based azimuth are unchanged, so existing code compiles and runs without modification.
* Improved sun position accuracy via the full Meeus ch. 25 model, ΔT/Terrestrial-Time handling, and refraction-corrected altitude (#64 (https://github.com/kostebudinoski/SunCalcNet/issues/64)).
* Improved sun rise/set/twilight accuracy with Newton-refined solar transit and independently solved rise/set times (#65 (https://github.com/kostebudinoski/SunCalcNet/issues/65)).
* Improved moon position accuracy using the truncated ELP-2000/82 series plus geocentric parallax; moon distance error drops from ~3500 km to ~20 km (#66 (https://github.com/kostebudinoski/SunCalcNet/issues/66)).
* Improved moon illumination accuracy (#67 (https://github.com/kostebudinoski/SunCalcNet/issues/67)).
* Improved moon rise/set accuracy with upper-limb horizon height and Newton refinement (#68 (https://github.com/kostebudinoski/SunCalcNet/issues/68)).
* Added Waxing flag to MoonIllumination (#69 (https://github.com/kostebudinoski/SunCalcNet/issues/69)).
* Added support for custom sun phase angles via a new GetSunPhases overload, SunPhaseAngle.Default, and SunPhaseName.Custom (#70 (https://github.com/kostebudinoski/SunCalcNet/issues/70)).

**1.2.3**
* Targeting net8.0
* Adds IEquatable interface to SunPhaseName class enabling direct object equality comparison.

**1.2.2**
* Targeting net7.0

**1.2.1**
* Targeting net6.0

**1.2.0**
* Targeting net5.0

**1.1.4**
* Update DateTimeOffset input parameters to DateTime.

**1.1.3**
* Fix setting time on the moon get times method.

**1.1.1**
* Add height to GetSunPhases method as optional parameter.
    Resolves: [mourner/suncalc#104](https://github.com/mourner/suncalc/issues/104)

**1.1.0**
* **Breaking** Extract moon calculations into seperate class.

**1.0.3**
* Fix a bug for locations in Scandinavian countries near the North Pole where there is polar day/night (the sun stays up or down for weeks at a time).