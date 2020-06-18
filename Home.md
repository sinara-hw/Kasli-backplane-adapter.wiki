# Kasli Backplane Adaptor

Backplane adapter for [Kasli](https://github.com/sinara-hw/Kasli/wiki) v1.1 and [VHDCI](https://github.com/sinara-hw/VHDCI_Carrier/wiki) carriers.  Required to access the 4x connectors (EEM 8-11) routed to the backplane on [Kasli](https://github.com/sinara-hw/Kasli/wiki) v1.1.

Design files (schematics, PCB layouts, BOMs) can be found at [Kasli-backplane-adapter/releases](https://github.com/sinara-hw/Kasli-backplane-adapter/releases).

Power supplies are filtered, it's an alternative to front panel power jack. Clock signal may be terminated if MMCX connector is not placed (see schematics).

![](https://user-images.githubusercontent.com/24512604/38029991-a3be270e-3297-11e8-8352-99baade266d0.jpg)

## Depreciation

No backplane was ever produced to match the connector on Kasli v1.1 and the idea was discontinued in favor of a [Compact PCI Serial](https://github.com/sinara-hw/meta/wiki/Compact-PCI-Serial-EEM-ecosystem) solution.  The backplane connector has been depreciated on Kasli from v2 onwards and this adaptor is no longer required to access EEM 8-11 on those boards.
 
Whilst it is also compatible with the VHDCI carrier, it only functions as a way of powering the card, and so is likely of little practical use (you can just mount a barrel connector instead of the backplane connector on VHDCI carrier if you want a way of powering it from the rear).


