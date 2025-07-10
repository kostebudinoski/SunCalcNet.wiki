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