# EDDI Scripts
Download EDDI [here](https://github.com/cmdrmcdonald/EliteDangerousDataProvider#eddi-the-elite-dangerous-data-interface)

## Add rotational period information when scanning a planet
**Location:** EDDI > Speech responder > Body scanned > Edit

These planets allow to race the sun in your SRV. Put this after the text _"for landing."_ to detect them easily.
```
{if event.landable:
    {set rotation to round(abs(event.rotationperiod) / 86400,2)}
    It has a
    {if rotation <= 0.5:
        fast
    |elif rotation > 20.0:
        slow
    |else:
        normal
    }
    rotational period of {rotation} days
    {if rotation <= 0.5:
        which allows you to race the sun in your SRV.
    |else:
        .
    }
}
```

## Automatically ADS when jumping in new system
**Location:** VA > ((EDDI jumped))

The 2 second pause is critical.

```
Begin Integer Compare : [System visits] Equals 1
    Pause 2 seconds
    Execute command, 'ι Use ADS' (and wait until it completes)
End Condition
```

**Location:** VA > Use ADS
```
Click <keybind> and hold for 10 seconds
```

