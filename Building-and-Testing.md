* Building

It appears that FMS does not come bundled with a build system.     I think GFDL still uses something called mkfs or something similar to that.     Alternatively we could steal the cmake wrapper for the build in GEOS.   No doubt it would need updating, but we need to eventually anyway ...

* Testing

Of course building is only half of the battle.   We need something that exercises FMS more fully.    We probably have to work with GFDL to properly test.   Possibly we even have to re-embed within a full model and test that way.   The good news is that bitwise identical answers should be possible.
