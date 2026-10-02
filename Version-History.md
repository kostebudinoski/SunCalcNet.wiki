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