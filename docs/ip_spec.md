<!-- editorconfig-checker-disable-file -->
<!-- YAML examples use two-space indentation. -->

# Define an IP Core

An `*.ip.yml` file describes one FPGA IP core: its identity, ports, interfaces,
parameters, source files, memory maps, and build settings. Only `vlnv` is
required.

## Start with the smallest valid file

```yaml
vlnv:
  vendor: ipcraft
  library: examples
  name: minimal_ip
  version: 1.0.0
```

Use a stable identity because generated projects and other IP cores may refer to
it.

## Understand the top-level sections

| Section | Purpose |
|---|---|
| `vlnv` | Required identity: vendor, library, name, and version |
| `description`, `author` | Human-readable ownership and purpose |
| `parameters` | Values exposed as HDL generics or parameters |
| `clocks`, `resets` | Clock and reset ports |
| `ports`, `interrupts` | Plain HDL ports and interrupt outputs |
| `busInterfaces` | AXI, Avalon, or custom interfaces |
| `memoryMaps` | Inline register maps or an imported `.mm.yml` file |
| `fileSets` | Source, constraint, software, and support files |
| `subcores` | Other IP cores required by this core |
| `simulation` | Testbench framework and simulator overrides |
| `targets` | Intended synthesis tools, such as Vivado or Quartus |
| `useBusLibrary` | Project-local directory containing bus definitions |
| `apiVersion` | Version of the IPCraft file format; see [File format versions](#file-format-versions) |
| `scaffold_pack` | Saved scaffold pack selection; normally managed by the editor |

## File format versions

`apiVersion` gives the version of the IPCraft file format. A file without
`apiVersion` uses version `1.0`.

| Version | Changes |
|---|---|
| `1.0` | First version |
| `1.1` | Bus interfaces use contracts. Avalon-MM active-low ports such as `read_n` are now a polarity of one port, set with `portPolarityOverrides`. New fields: `portPolarityOverrides`, `portNameOverrides`, and `interfaceProperties`. See [Bus Interface Conformance](bus-interface-conformance.md). |
| `1.2` | Port field metadata. New fields: `fields` on `ports` and conduit ports, and `portFields` on bus interfaces (see [Describe the fields of a port](#describe-the-fields-of-a-port)). |
| `1.3` | Version scheme, version references and packet formats. New fields: `vlnv.versionScheme`, which says how `vlnv.version` is structured (see [Choose a version scheme](#choose-a-version-scheme)); `$version` reset values and `versionHistory` in the memory maps of the core (see [Version references](memory_map_spec.md#refer-to-the-ip-version)); and `packetFormatRef` on bus interfaces of a streaming bus type (see [Assign a packet format](#assign-a-packet-format)). |
| `1.4` | Banked register arrays. New field: `selector` on a register array in the memory maps of the core (see [Create a banked register array](memory_map_spec.md#create-a-banked-register-array)). |

Rules for tools:

- A tool reads all versions up to the latest version that it supports.
- A tool does not read a file that declares a newer version. It reports an
  error.
- A tool can upgrade a file to the latest version. The upgrade changes the
  file to the new form and sets `apiVersion`.

## Set the IP identity

`vlnv` means vendor, library, name, and version.

```yaml
vlnv:
  vendor: my-company.com
  library: peripherals
  name: timer_core
  version: 1.2.0

description: Four-channel timer
author: Hardware Team
```

All four `vlnv` fields are required. Use names that remain valid in generated
HDL and vendor projects.

## Choose a version scheme

`version` is text. The optional `versionScheme` field says how that text is
structured, so a register can hold it as a number.

```yaml
apiVersion: "1.3"
vlnv:
  vendor: my-company.com
  library: peripherals
  name: timer_core
  version: 1.2.0
  versionScheme: major.minor.patch
```

| `versionScheme` | `version` must be | Components |
|---|---|---|
| `free` (default when absent) | Any non-empty text | None |
| `major.minor` | Two numbers, such as `1.2` | `major`, `minor` |
| `major.minor.patch` | Three numbers, such as `1.2.0` | `major`, `minor`, `patch` |
| `major.feature.minor.patch` | Four numbers, such as `1.2.0.1` | `major`, `feature`, `minor`, `patch` |

Each number is a whole number from 0 to 255 without leading zeros, so it fits in
8 bits. Quote a two-component version such as `"1.10"`; unquoted, YAML reads it
as a decimal number.

A numeric scheme lets a memory map refer to the version with `$version`
references. A `free` version has no numeric value, so only the CRC references
`$version.crc8` and `$version.crc16` are valid with it. See
[Version references](memory_map_spec.md#refer-to-the-ip-version).
Declare `apiVersion: "1.3"` in a file that sets `versionScheme`, and in every
`.ip.yml` whose memory maps, inline or imported, use `$version` references or a
`versionHistory`. A memory map file has no `apiVersion` of its own, so the
core's version is what makes a tool that does not know these keys refuse the
core instead of reading the references as `0`. A tool refuses to generate a
versioned memory map whose core declares an older version.

## Add parameters

Parameters become VHDL generics or Verilog parameters. A port or bus width can
refer to a parameter by name.

```yaml
parameters:
  - name: DATA_WIDTH
    displayName: Data width
    value: 32
    dataType: integer
    min: 8
    max: 128
    description: Width of the data path
```

| Field | Purpose |
|---|---|
| `name` | Required HDL name |
| `value` | Default value |
| `dataType` | `integer`, `natural`, `boolean`, or `string` |
| `displayName` | Friendly label in vendor tools |
| `min`, `max` | Inclusive integer limits |
| `allowedValues` | List of allowed choices; use instead of `min` and `max` |
| `uiPage`, `uiGroup` | Placement in generated configuration screens |
| `description` | Short explanation for users |

If `uiGroup` is set, `uiPage` must also be set.

## Add clocks and resets

Clock and reset associations use the physical `name` fields, not
`logicalName`.

```yaml
clocks:
  - name: i_clk
    logicalName: CLK
    direction: in
    frequency: 100MHz
    associatedReset: i_rst_n

resets:
  - name: i_rst_n
    logicalName: RESET_N
    direction: in
    polarity: activeLow
    associatedClock: i_clk
```

| Field | Clock | Reset |
|---|---|---|
| `name` | Required physical HDL port | Required physical HDL port |
| `logicalName` | Logical name used by packaging tools | Logical name used by packaging tools |
| `direction` | `in`, `out`, or `inout` | `in`, `out`, or `inout` |
| `width` | Integer, parameter, or width expression | Integer, parameter, or width expression |
| `frequency` | Text such as `100MHz` | Not used |
| `polarity` | Not used | `activeHigh` or `activeLow` |
| `associatedReset` | Name of a reset | Not used |
| `associatedClock` | Not used | Name of a clock |

## Add plain ports and interrupts

Use `ports` for signals that are not supplied by a bus definition.

```yaml
ports:
  - name: o_data
    direction: out
    width: DATA_WIDTH
    description: Parallel output

interrupts:
  - name: o_irq
    logicalName: IRQ_OUT
    direction: out
    sensitivity: LEVEL_HIGH
    associatedBusInterface: S_AXI
    associatedClock: i_clk
    description: Interrupt request
```

A width can be an integer, a parameter name, or an arithmetic expression such
as `clog2(FIFO_DEPTH)`. Supported functions are `clog2`, `log2`, `ceil`,
`floor`, `abs`, `min`, and `max`.

Interrupt sensitivity can be `LEVEL_HIGH`, `LEVEL_LOW`, `EDGE_RISING`, or
`EDGE_FALLING`. `associatedBusInterface` names the memory-mapped slave whose
register map raises the interrupt, while `associatedClock` names its clock
domain.

## Add a bus interface

```yaml
busInterfaces:
  - name: S_AXI
    type: ipcraft:busif:axi4_lite:1.0
    mode: slave
    physicalPrefix: s_axi_
    associatedClock: i_clk
    associatedReset: i_rst_n
    memoryMapRef: CSR
    portWidthOverrides:
      AWADDR: 12
      ARADDR: 12
```

| Field | Purpose |
|---|---|
| `name` | Required interface name |
| `type` | Bus definition identifier |
| `mode` | Mode declared by the resolved bus contract. Built-ins use `master`, `slave`, `source`, `sink`, or `conduit`; custom contracts may declare other names. |
| `physicalPrefix` | Prefix added to generated HDL port names |
| `associatedClock`, `associatedReset` | Physical clock and reset names |
| `memoryMapRef` | Name of the memory map served by the interface |
| `useOptionalPorts` | Optional logical ports to include |
| `portWidthOverrides` | Logical port widths that differ from the bus definition |
| `interfaceProperties` | Contract-defined semantic values such as Avalon-ST symbol layout or Avalon-MM pending transactions |
| `endianness` | Data byte order; for Avalon-ST, `big` places the first symbol in the most-significant data bits |
| `array` | Rules for creating several similar interfaces |
| `conduitPorts` | User-defined signals for a custom conduit |
| `description` | Short explanation of the interface |

### Choose a built-in bus type

| Type | Common modes |
|---|---|
| `ipcraft:busif:axi4_lite:1.0` | `master`, `slave` |
| `ipcraft:busif:axi4_full:1.0` | `master`, `slave` |
| `ipcraft:busif:axi_stream:1.0` | `master`, `slave` |
| `ipcraft:busif:avalon_mm:1.0` | `master`, `slave` |
| `ipcraft:busif:avalon_st:1.0` | `source`, `sink` |

See `bus_definitions/` for logical port names, default widths, directions, and
optional ports. See [Bus Interface Conformance](bus-interface-conformance.md)
for contract rules, aliases, semantic properties, and derived-width examples.

### Include optional ports

```yaml
useOptionalPorts:
  - TLAST
  - TKEEP
  - TUSER
```

Use the logical names from the bus definition. `portWidthOverrides` uses those
same names and accepts an integer or parameter name.

### Create an interface array

```yaml
busInterfaces:
  - name: M_AXIS
    type: ipcraft:busif:axi_stream:1.0
    mode: master
    array:
      count: 4
      indexStart: 0
      namingPattern: M_AXIS_CH{index}
      physicalPrefixPattern: m_axis_ch{index}_
```

`count`, `namingPattern`, and `physicalPrefixPattern` are required inside
`array`. `indexStart` defaults to zero.

### Define a custom conduit

```yaml
busInterfaces:
  - name: DEBUG
    type: ipcraft:busif:conduit:1.0
    mode: conduit
    physicalPrefix: dbg_
    conduitPorts:
      - name: trace_data
        direction: out
        width: DATA_WIDTH
      - name: trigger
        direction: in
        width: 1
        presence: optional
```

Use `useBusLibrary` when the project keeps reusable custom bus definitions in a
local directory. See `examples/xcvr_loopback/` for a complete example.

## Describe the fields of a port

Use `fields` to name the bit ranges of a packed port, such as a status word or
an AXI-Stream `TDATA` payload. A file that uses port fields declares
`apiVersion: '1.2'`. Port fields are metadata only. Generators ignore them, and
generated HDL does not change.

There are three places for port fields:

| Port kind | Location | Key |
|---|---|---|
| Top-level port | `ports[]` | `fields: [...]` |
| Conduit port | `busInterfaces[].conduitPorts[]` | `fields: [...]` |
| Bus interface port | `busInterfaces[]` | `portFields: { <logicalName>: [...] }` |

`portFields` is keyed by the logical port name from the bus definition, like
`portWidthOverrides`. It applies to every instance of an array interface.
Clocks, resets, and interrupts do not take fields.

```yaml
ports:
  - name: o_status
    direction: out
    width: 16
    fields:
      - name: state
        bits: "[3:0]"
        enumeratedValues:
          0: IDLE
          1: RUN
      - name: level
        offset: 8
        width: 8

busInterfaces:
  - name: s_axis
    type: ipcraft:busif:axi_stream:1.0
    mode: slave
    physicalPrefix: s_axis_
    portFields:
      TDATA:
        - name: sample
          bits: "[23:0]"
```

A port field uses the bit-field format of a register, without `access` and
`resetValue`.

| Key | Required | Meaning |
|---|---|---|
| `name` | yes | Field name, unique within the port |
| `bits` | one position form | Inclusive range `"[msb:lsb]"`, or `"[n]"` for one bit |
| `offset`, `width` | one position form | Start bit (LSB = 0) and number of bits, as an alternative to `bits` |
| `description` | no | Free text |
| `enumeratedValues` | no | Map `{value: name}` |

Rules:

- Bit 0 is the LSB of the HDL vector as declared. This does not depend on
  `endianness`.
- Fields can leave gaps. Fields must not overlap.
- Positions are integers. For a port whose width is a parameter, an expression,
  or comes from a bus definition, positions are checked against the width
  resolved with the parameter defaults.

## Assign a packet format

A bus interface of a streaming bus type (AXI4-Stream, Avalon-ST, or a custom bus
whose contract declares `interfaceKind: streaming`) can name the format of the
packets it carries. The format lives in a separate `*.pkt.yml` file, see
[Define a Stream Packet Format](packet_format_spec.md).

```yaml
busInterfaces:
  - name: m_axis
    type: ipcraft:busif:axi_stream:1.0
    mode: master
    portWidthOverrides: { TDATA: 64 }
    packetFormatRef: packets/telegram.pkt.yml#telegram
```

The reference is `<path relative to the .ip.yml>#<format name>`. The format's
`dataWidth` must equal the resolved data width of the interface. When the
interface also has `portFields`, the packet format is authoritative.

## Connect a memory map

Keep a register map in a separate file for most projects:

```yaml
memoryMaps:
  import: timer_core.mm.yml
```

An inline list is also valid:

```yaml
memoryMaps:
  - name: CSR
    addressBlocks:
      - name: REGS
        baseAddress: 0
        range: 4K
        registers: []
```

`memoryMapRef` on a bus interface must match the imported or inline map name.
See [Define a memory map](memory_map_spec.md) for register details.

Inline maps accept `$version` references in `resetValue`. They do not accept
`versionHistory`; use an imported file for a version history.

## List project files

```yaml
fileSets:
  - name: RTL Sources
    files:
      - path: rtl/timer.vhd
        type: vhdl
        version: "2008"
      - path: rtl/timer_core.vhd
        type: vhdl
        managed: false

  - name: Simulation
    files:
      - path: tb/test_timer.py
        type: python
```

| Field | Default | Purpose |
|---|---|---|
| `path` | Required | Path relative to the `.ip.yml` file |
| `type` | Required | File type |
| `managed` | `true` | Whether generation may overwrite an existing file |
| `version` | Tool default | VHDL or Verilog language version |
| `isIncludeFile` | `false` | Marks an include file |
| `logicalName` | Empty | HDL library name |
| `description` | Empty | Human-readable purpose |

When `managed` is `false`, generation creates a missing file once and preserves
it on later runs. IPCraft uses this for user-owned implementation files.

Supported file types are `vhdl`, `verilog`, `systemverilog`, `xdc`, `sdc`,
`ucf`, `cHeader`, `cSource`, `cppHeader`, `cppSource`, `python`, `makefile`,
`pdf`, `markdown`, `text`, `tcl`, `yaml`, `json`, `xml`, and `unknown`.

For VHDL, `version` accepts `87`, `93`, `2002`, `2008`, or `2019`. For
Verilog, it accepts `95` or `2001`. Vivado can preserve the version per file.
Quartus uses a project-wide VHDL setting, so a per-file version does not change
Platform Designer output.

## Add sub-core dependencies

Use a VLNV string when normal discovery is enough:

```yaml
subcores:
  - ipcraft:primitives:fifo_sync:1.0.0
```

Use an object when the dependency has a project-relative path:

```yaml
subcores:
  - vlnv: ipcraft:primitives:fifo_sync:1.0.0
    path: ../fifo_sync
```

## Set simulation options

```yaml
simulation:
  topLevel: timer_test_top
  framework: cocotb
  engine: ghdl
  compileArgs:
    - --std=08
  simArgs:
    - --wave=timer.ghw
  env:
    TEST_MODE: regression

targets:
  - vivado
  - quartus
```

`framework` can be `cocotb` or `vunit`. `engine` can be `ghdl`, `icarus`,
`verilator`, or `questa`. These values override the matching workspace settings
for this IP core.

## Continue with an example

- `templates/minimal.ip.yml` for the smallest file
- `templates/axi_slave.ip.yml` for a register-based AXI4-Lite core
- `templates/avalon_peripheral.ip.yml` for Avalon interfaces
- `examples/comprehensive_axi/` for broad AXI coverage
- `examples/comprehensive_avalon/` for broad Avalon coverage
