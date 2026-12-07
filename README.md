# RCBus KiCad Library and Templates

KiCad 10 symbols, footprints and project templates for building
[RCBus](https://smallcomputercentral.com/rcbus/) modules, following the
RCBus Specification v1.0.

## Contents

```
library/
  symbols/rcbus.kicad_sym          RCBus connector symbols
  footprints/rcbus.pretty/         RCBus right-angle header footprints
templates/
  rcbus-medium/                    "Medium" module, 80-pin (2x40) bus header
  rcbus-40-medium/                 "Medium" module, 40-pin (1x40) bus header
```

### Symbols

| Symbol       | Pins | Pin names for the processor-specific pins (37-48, 77-80)          |
|--------------|------|-------------------------------------------------------------------|
| RCBus        | 80   | Generic backplane names: `p37`-`p48`, `p77`-`p80`                 |
| RCBus-40     | 40   | Generic backplane names: `p37`-`p40`                              |
| RCBus-40-Z80 | 40   | RCBus-Z80: `~{INT1}`, `IEI`, `IEO`, `USR4`                        |
| RCBus-Z80    | 80   | RCBus-Z80: `~{INT1}`, `IEI`, `IEO`, `~{BAI}`, `~{BAO}`, `~{INT2}` |
| RCBus-68xx   | 80   | RCBus-68xx: `~{FIRQ}`, `E`, `R/~{W}`                              |
| RCBus-68k    | 80   | Non-standard extensions (A24-A31, FC0-FC2, etc.)                  |

Active-low signals use KiCad's overbar notation, e.g. `~{RESET}`.

### Footprints

| Footprint                      | Description                             |
|--------------------------------|-----------------------------------------|
| RCBUS-80-HDR-2X40-A-M-R-2.54MM | 2x40 right-angle male header, 2.54 mm   |
| RCBUS-40-HDR-1X40-A-M-R-2.54MM | 1x40 right-angle male header, 2.54 mm   |

Pads are numbered the RCBus way: pins 1-40 along the row nearest the board
edge and 41-80 along the second row. KiCad's stock `PinHeader_2x40` footprints
number pins zig-zag across the rows, so **do not** swap them in for these.
The 1x40 footprint places pins 1-40 in the same position as the 2x40.

## Library setup

The templates reference the library by the nickname `rcbus`, through a path
variable, so the library only needs to be set up once per machine.

1. Clone this repository.
2. In KiCad, open **Preferences → Configure Paths…** and add a path variable:

   | Name        | Path                                 |
   |-------------|--------------------------------------|
   | `RCBUS_LIB` | `<path to this repository>/library`  |

3. Open **Preferences → Manage Symbol Libraries…**, and on the **Global
   Libraries** tab add:

   | Nickname | Library Path                           |
   |----------|----------------------------------------|
   | `rcbus`  | `${RCBUS_LIB}/symbols/rcbus.kicad_sym` |

4. Open **Preferences → Manage Footprint Libraries…**, and on the **Global
   Libraries** tab add:

   | Nickname | Library Path                           |
   |----------|----------------------------------------|
   | `rcbus`  | `${RCBUS_LIB}/footprints/rcbus.pretty` |

The nickname must be exactly `rcbus`: the templates' schematics and boards
refer to `rcbus:RCBus`, `rcbus:RCBUS-80-HDR-2X40-A-M-R-2.54MM` and so on.

## Template setup

KiCad lists user templates from the folder in the `KICAD_USER_TEMPLATE_DIR`
path variable (see **Preferences → Configure Paths…**). On Linux this is
usually `~/.local/share/kicad/10.0/template`.

Copy or link each template folder there. Linking keeps the template up to date
with this repository:

```sh
ln -s "$PWD/templates/rcbus-medium"    ~/.local/share/kicad/10.0/template/rcbus-medium
ln -s "$PWD/templates/rcbus-40-medium" ~/.local/share/kicad/10.0/template/rcbus-40-medium
```

Then use **File → New Project from Template…** and pick **RCBus Medium
Module** or **RCBus-40 Medium Module** from the **User Templates** tab.

## License

The libraries and templates are licensed under CC-BY-SA 4.0 with an exception
for designs that use them, the same license as KiCad's own libraries. See
[LICENSE.md](LICENSE.md).
