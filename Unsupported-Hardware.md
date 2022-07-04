On this page I will try document all the weird specific hardware incompatibilities I have found. 

This will mostly include individual components like memory modules or disks.

## Disclaimer
Keep in mind that powerLabel is currently only being tested on a small set of HP and Dell workstations and laptops.

This means that there most likely are uncountable incompatibilities that are not yet noted here.

## Categories
* [Motherboards](https://github.com/ItsSiem/powerLabel/wiki/Unsupported-Hardware#motherboards)
* [Bioses](https://github.com/ItsSiem/powerLabel/wiki/Unsupported-Hardware#bioses)
* [Processors](https://github.com/ItsSiem/powerLabel/wiki/Unsupported-Hardware#processors)
* [Memory](https://github.com/ItsSiem/powerLabel/wiki/Unsupported-Hardware#memory)
* [Disks](https://github.com/ItsSiem/powerLabel/wiki/Unsupported-Hardware#disks)
* [Video controllers](https://github.com/ItsSiem/powerLabel/wiki/Unsupported-Hardware#video-controllers)


## Motherboards
So far, I have not found completely incompatible motherboards. However it should be noted that powerLabel is only being tested on a limited amount of business workstations, primarily made by HP and DELL. It is very likely that should powerLabel be used on a consumer motherboard, it will not always give the desired result. If you do intend to use powerLabel on other systems you most likely need to change or add regexes for the motherboard model and probably also for the cpu's.

* Probably most consumer motherboards

## Bioses
The bios, having only two properties (version and date), is to my experience quite unlikely to have detection failures.
* None

## Processors
* Some AMD CPU's (they will get trimmed by the Intel regexes, they will probably still be recognizable)

## Memory
* **[M393B4G70EMB-CK0](https://www.memory4less.com/samsung-m393b4g70emb-ck0)** (Samsung 32GB PC3-12800R) does not populate the capacity field for some reason. Discovered at [T7500 Compatibility](https://github.com/ItsSiem/powerLabel/issues/3).

## Disks
* [Disks larger then 1TB are rounded down to an interger](https://github.com/ItsSiem/powerLabel/issues/2) this is a known issue and will get fixed. I have encountered this issue with SSD's larger then 1TB. However this behaviour only affects the UI the true capacity is getting stored in the database.

## Video controllers
**NOTE:** The videocontrollers have a vram attribute, however this value is stored as an unsigned 32 bit integer these integers max out at 4GB(in bytes). This means that the size of the vram attribute is limited to 4GB.
* None