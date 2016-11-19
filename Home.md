**EDDI Scripts**

``
{if event.landable
    {set rotation to round(event.rotationperiod / 86400,1)}
    It has a
    {if rotation <= 0.5:
        fast
    |elif rotation > 20.0:
        slow
    |else:
        normal
    }
    rotational period of {rotation} days.
}
``