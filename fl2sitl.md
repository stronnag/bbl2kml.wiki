# fl2sitl

## Overview

`fl2sitl` is a "shim" that sits between a blackbox file / `blackbox_decode` and the INAV SITL (Software in the loop) desktop application. This allows blackbox logs to be replayed into the INAV SITL for visualisation or investigation.

Tools such as:
* [MWP](https://github.com/stronnag/mwptools) (Somewhat pointless as MWP provides somewhat better BBL visualisation directly)
* [INAV Configurator](https://github.com/iNavFlight/inav-configurator)
* Any other visualisation / analysis tool that understands MSP

Please note that the INAV SITL has been merged for INAV 6.1.

Note that as the visualisation is driven by the SITL, it is necessary for the SITL to be provided with all the information it needs to 'fly' the vehicle effectively. For example, if the BBL contains a WP mission, the mission must be loaded into the SITL before the 'vehicle' is armed.
This is described in [some more detail](#runtime-behaviours) later.

**Important** : As the SITL is being driven from a Blackbox log (with predetermined outcome), the need for a mission file for WP flights is significant; otherwise, once WP mode is commanded, the SITL FC will enter "missing mission" procedure (RTH), and then get confused as the sensors indicate a different outcome. It is possible to generate a reasonable representation of a missing mission file from a log via [log2mission](https://stronnag.github.io/bbl2kml/#log2mission).

## Usage

**fl2sitl** is a terminal / command line application. It must be run from a shell terminal (`*sh` on POSIX platforms,  `cmd` or `powershell` on Windows). It requires:

* A [configuration file](#configuration)
* The name of a BBL file

```
$ fl2sitl --help
Usage of fl2sitl [options] file...
  -eeprom string
    	EEprom name
  -index int
    	Log index
  -interval int
    	Sampling Interval (ms) (default 100)
  -listen string
    	Listening port (default ":49000")
  -mission string
    	Optional mission file name
  -mission-index int
    	Optional mission file index
  -nostart
    	Don't start the SITL
  -rebase string
    	rebase all positions on lat,lon[,alt]
  -txport int
    	host:port for serial TX (default 5761)
  -verbose int
    	Verbosity
  -version
    	Just show version
```

Please note that:

* All options are optional
  - `-eeprom` may to used to override the default set in the [configuration file](#configuration).
  - `-index` is required for BBL files containing multiple logs
  - `-verbose` sets the amount of status / logging / debug information provided. Unless you're investigating a problem the default of 0 will suffice, otherwise 3 is useful.
  - `-mission` and `-mission-index` will load a (multi) mission into the SITL.
  - The IP settings are the SITL defaults.

`fl2sitl` opens the Xplane protocol UDP port and starts the `INAV_SITL`, with default SITL settings from the [configuration file](#configuration).

## Runtime behaviours

### `fl2sitl`

Once executed, `fl2sitl`

* Creates the Xplane protocol socket
* Invokes `INAV_SITL` with parameters from the [configuration file](#configuration).
* Creates the `MSP-RX` TCP socket (`UART2`)
* Starts the BBL reader
* Obtains switch settings from the SITL FC
* Waits the SITL FC to be ready to arm
* Prompts the user to arm the SITL FC
* Once the SITL FC is armed:
  - Updates the SITL with sensor data from the BBL
  - Updates the MSP-RX with stick data
  - Updates the MSP-RX with RSSI

### Visualisation or analysis tool

Once the SITL is ready (MSP-RX is running), but prior to arming the user should ensure the SITL has any additional data necessary to 'fly' the log. In particular, if the log includes waypoints, the relevant mission is loaded into the 'SITL' via the SITL's UART1 MSP port, either with `-mission` or externally with `mwp` / `impload` / `INAVConfigurator` etc. It is also possible to save missions to the SITL EEPROM and 'Load Mission from EEPROM'.

### Command Keys

The user controls the behaviour via key-presses in `fl2sitl`.

* `A`, `a` : Arm the SITL FC
* `U` : Disarm the SITL FC
* `Q`, `q`, Ctrl-C : Quits `fl2sitl` (and disarms if necessary), terminates the SITL.

### Sample Session

The following sequence illustrates a sample session. Note that:

* After `******** Opened RX **************`, `fl2sitl` will interrogate the SITL (via UART2) to get the switch settings and other necessary settings.
* At `** Ready to arm (Press 'A' to arm) **`, the user connected `mwp` to `tcp://localhost:5760` (SITL UART1). Note that at this stage,
  - The user restored the previously saved mission from EEPROM (or loaded the mission if not stored)
  - The user noted that the altitude had settled; this often takes c 10 seconds.
* The user pressed `A` to instruct `fl2sitl` to "arm" the SITL via the arming switch.
* The SITL "flys" the flight, using sensor and stick data supplied by `fl2sitl` from the Blackbox log.
* At the end of log, the SITL FC is disarmed and the SITL closed down.
* `fl2sitl` exits

```
$ fl2sitl  ~/LOG00022.TXT
Log      : LOG00022.TXT / 1
Flight   :  on 2020-11-08 14:08:22
Firmware : INAV 2.3.0 (063ba5a) MATEKF722 of Jan 19 2020 20:20:56
Size     : 13.50 MB
INAV 6.1.0 SITL
[SYSTEM] Init...
[SIM] Waiting for connection...
[SOCKET] xplane address = [::1]:49000, fd=0
[fl2sitm] 16:03:44.565116 Failed to open RX dial tcp [::1]:5761: connect: connection refused
[fl2sitm] 16:03:44.667118 Failed to open RX dial tcp [::1]:5761: connect: connection refused
[SIM] Connection with X-Plane successfully established.
[EEPROM] Loaded '/home/jrh/sitl-eeproms/fw-eeprom.bin' (32768 of 32768 bytes)
[SOCKET] Bind TCP :: port 5760 to UART1
[SOCKET] Bind TCP :: port 5761 to UART2
[SOCKET] ::1 connected to UART2
[fl2sitm] 16:03:44.768109 ******** Opened RX **************
[fl2sitm] 16:03:46.396847 INAV v6.1.0 SITL (3949da89) API 2.5
[fl2sitm] 16:03:46.528840 "BenchyMcTesty"
[fl2sitm] 16:03:46.616873 ARM;PREARM;ANGLE;HORIZON;TURN ASSIST;HEADING HOLD;CAMSTAB;NAV POSHOLD;LOITER CHANGE;NAV RTH;NAV WP;HOME RESET;GCS NAV;WP PLANNER;MISSION CHANGE;NAV CRUISE;NAV COURSE HOLD;SOARING;NAV ALTHOLD;MANUAL;NAV LAUNCH;SERVO AUTOTRIM;AUTO TUNE;AUTO LEVEL;BEEPER;OSD OFF;BLACKBOX;KILLSWITCH;FAILSAFE;CAMERA CONTROL 1;CAMERA CONTROL 2;CAMERA CONTROL 3;OSD ALT 1;OSD ALT 2;OSD ALT 3;
[fl2sitm] 16:03:46.616947 RC init done
[fl2sitm] 16:03:50.288850 ** Ready to arm (Press 'A' to arm) **
[SOCKET] 127.0.0.1 connected to UART1
[fl2sitm] 14:47:05 Armed
[fl2sitm] 15:01:14 Disarming ...
[fl2sitm] 15:01:15 Cleanup ...
[fl2sitm] 15:01:17 Done
[fl2sitm] 15:01:17 Serial Read EOF
```

* `[fl2sitl]` prefix indicates `fl2sitl` specific messages.
* `INAV 6.0.0 SITL`, `[SYSTEM]`, `[SIM]` `[EEPROM]` and other capitalised / bracketed messages are from the SITL.
* Other, non-prefixed message are from generic `fl2x` log reading

Example images from the visualisation are [provided](#sample-visualisation-images).

## Configuration

### `fl2sitl` Configuration File

The configuration file should be in the OS specific canonical directory for user configuration files in a `fl2x` subdirectory (so `$HOME/.config/fl2x` for POSIX platforms and `$LOCALAPPDATA/fl2x` on Windows). The file is named `fl2sitl.conf`.

The following keys (*inter-alia*) are recognised. Blank lines and lines starting with `;` or `#` are ignored.

* `sitl` : The SITL to run. If no path component is given, `fl2sitl` assumes it may be found on `$PATH`.
* `eeprom-path` : The path to find eeproms.
* `default-eeprom` : The default eeprom to use (if `--eeprom` is not given)
* `simport` : The UDP port for the emulated X-Plane protocol. The default is 49000, which is what the SITL expects.
* `failmode` : How to treat failsafe, default is `ignore`; other options are `nopulse` (recommended) or a throttle value (in us), e.g. `800`.
* `simip` : The name of the machine running `fl2sim`, e.g. `localhost`, `eeyore.daria.co.uk`, `::1`, `fe80::18b0:85ff:fe48:a70f`, `127.0.0.1`, i.e. a known host name, an IpV6 address or an IPv4 address.

For example:

```
$ cat $HOME/.config/fl2x/fl2sitl.conf
# SITL-sim settings

sitl = inav_6.1.0_SITL
eeprom-path = $HOME/sitl-eeproms
default-eeprom = fw-eeprom.bin

# failmode = nopulse / ignore / Throttle value (default is ignore)
# failmode = 800
# failmode = ignore

failmode = nopulse

# SITL dependent, alas
simip = localhost

# For older SITL versions, you need instead:
#simport = 49000
#simip=127.0.0.1
```

Environment variables will be expanded for `sitl` and `eeprom-path` as required.

### SITL Configuration

The SITL "eeprom" must be configured to support the replay requirement. As you can have multiple EEPROMS, you may wish to have a specific EEPROM for use with `fl2sitl`, as it requires specific settings that may not the compatible with other use cases (e.g. with a real TX or joystick).

The following settings are known to work:

```
# features
feature GPS
feature VBAT

# Receiver: Channel map
map AERT

# Ports
serial 0 1 115200 115200 0 115200
serial 1 1 115200 115200 0 115200

# Modes [aux]
## As needed for the modes used by your BBL ###

set acc_hardware = FAKE
set mag_hardware = NONE
set baro_hardware = FAKE
set gps_provider = FAKE
set vbat_meter_type = FAKE
set current_meter_type = FAKE
set receiver_type = MSP
set rssi_source = MSP
set align_mag = CW270FLIP

set nav_extra_arming_safety = ALLOW_BYPASS

# After the first usage, this saves startup time (c. 15 seconds)
set init_gyro_cal = OFF

## In order for recovery from FAILSAFE to be recognised reliably
set failsafe_stick_threshold = 0
```

You can configure the SITL eeprom with the INAV Configurator, or via the CLI using mwp's `cliterm`  or other any IP "telnet" like tool, e.g.:

```
# In one shell terminal (tab)
$ inav_6.1.0_SITL --path $HOME/sitl-eeproms/fw-eeprom.bin
# In a second shell terminal (tab)
# cliterm -d tcp://localhost:5760
# Or, if you don't use mwptools
### netcat
# nc localhost 5760
### or even telnet
$ telnet localhost 5760
Trying ::1...
Connected to localhost.
Escape character is '^]'.
```
In the latter two cases (`nc`, `telnet`) or similar, you will need to type `#` and `Enter` to get to the SITL CLI.

Note that `fl2sitl` uses `receiver_type = MSP` with a map of `AERT` (MSP RX default). `fl2sitl` assumes that `ALLOW_BYPASS` is set and asserts full right rudder while arming.

Having the required modes set is important, as `fl2sitl` needs to send switch settings to the `inav_SITL` as flight modes (from the BBL) are transposed into switch settings (with are then sent to the SITL as `MSP RC` TX values).

## Architecture

The following diagram shows the relationship between the Blackbox log file, `blackbox_decode`, `fl2sitl`, `inav_SITL` and the visualisation.

```
+------------------+
|   Blackbox Log   |
+--------+---------+     +------------------------------+
         |               |                              |
 +-------v-------+       |            fl2sitl           |
 |               |  CSV  |                              |
 |blackbox_decode+------>|                              |
 |               |(pipe) |                              |
 +---------------+       |  +------+        +-------+   |
                         |  |  UDP |        |  TCP  |   |   +-------------------+
                         +--+---+--+--------+-+---^-+---+   |   Visualisation   |
                                |             |   |         |                   |
                   X-Plane      |        MSP  |   |  MSP    |        MWP        |
               Sensor Procotcol |       Status|   | TX/RX   | INAV Configurator |
                                |             |   |         |Some other MSP tool|
                         +--+---v--+--------+-v---+-+---+   |                   |
                         |  |  UDP |        |  TCP  |   |   +---------^---------+
                         |  +------+        | UART2 |   |             |
                         |                  +-------+   |             |
                         |                              |             |
                         |                      +-------+             |
                         |         INAV_SITL    |  TCP  |             |
                         |                      | UART1 +-------------+
                         |                      +-------+
                         |                              |
                         +------------------------------+
```

## Installation

From version 1.0.7, `fl2sitl` is released as part of the `bbl2kml` project. Prior to that, it was necessary to install from source.

* Clone [the bbl2kml repository](https://github.com/stronnag/bbl2kml.git)
* `cd bbl2kml`
* Follow the [build instructions](https://stronnag.github.io/bbl2kml/#build-and-install)

## Sample Visualisation Images

### Soon after start of mission

![Start](images/start_sitl.png)

### Near the end of log (after WP, Failsafe, PH, RTH and Cruise Modes)

![End](images/end_sitl.png)

## Images

Executable SITL images for various OS (from INAV `release_6.1.0`, 2023-03-28)

| OS / Arch | Notes |
| --------- | ----- |
| [FreeBSD / amd64](assets/SITLs/freebsd/inav_6.1.0_SITL.zst) | Built on FreeBSD 13.1, gcc 12.2 |
| [Linux / aarch64](assets/SITLs/linux/aarch64/inav_6.1.0_SITL.zst) | Built on Arch, gcc 12.2 |
| [Linux / amd64](assets/SITLs/linux/amd64/inav_6.1.0_SITL.zst) | Built on Debian 11, gcc 10.2 |
| [Linux / ia32](assets/SITLs/linux/ia32/inav_6.1.0_SITL.zst) | Built on Debian 11, gcc 10.2 |
| [Linux / riscv64](assets/SITLs/linux/riscv64/inav_6.1.0_SITL.zst) | Built on Arch, gcc 12.2 |
| [Windows / amd64](assets/SITLs/windows/inav_6.1.0_SITL.w64.zip) | Built on Windows 10, gcc 11.3 |

## Remote operation

It is not necessary to run `fl2sitm` and `inav_6.1.0_SITL` on the same machine. In the example below we run `fl2sitm` on host `eeyore` and `inav_6.1.0_SITL` on host `wol`. `##<n>##` indicates a note expanded later.

### `fl2sitl` host

```
[jrh@eeyore]$ fl2sitl --verbose 3  --nostart /t/inav-contrib/logfs.TXT                ##<1>##
Flight   :  on 2019-02-08 15:21:13
Firmware : INAV 2.1.0 (7bdd5967e) OMNIBUSF4V3 of Jan 22 2019 09:39:17
Size     : 32.03 MB
Log      : logfs.TXT / 1
[fl2sitm] 11:34:19.594859 Conf = {sitl:inav_6.1.0_SITL ip:localhost port: path:$HOME/sitl-eeproms eeprom:fw-eeprom.bin mintime:100 failmode:53456}
...
[fl2sitm] 11:35:49.596537 Got connection [aaaa:bbbb:cccc:0:eeee:ffff:cccc:eeee]:49469 ##<2>##
...
[fl2sitm] 11:35:51.763916 RC init done                                                ##<3>##
...
[fl2sitm] 11:35:55.388629 ** Ready to arm (Press 'A' to arm) **
...
[fl2sitm] 11:36:01.777696 Armed
[fl2sitm] 11:36:01.777765 Mode change <> => <Angle>
...
[fl2sitm] 11:36:11.781475 Stats 20s: Tx: 173 RSSI 37 Stats 172 (0)
[fl2sitm] 11:36:11.804217 Quit                                                        ##<4>##
[fl2sitm] 11:36:11.804238 Disarming ...
[fl2sitm] 11:36:11.804253 DisArming on chan 10 at 1002
[fl2sitm] 11:36:16.805048 Cleanup ...
[fl2sitm] 11:36:19.305644 Done
```

### `inav_6.1.0_SITL` host

```
#  Starting the SITL on "wol" .... with "sim" running on "eeyore"                     ##<5>##
jrh@wol]$ inav_6.1.0_SITL --path ~/sitl-eeproms/fw-eeprom.bin --simip eeyore --sim xp
INAV 6.1.0 SITL
[SYSTEM] Init...
[SIM] Waiting for connection...
[SOCKET] xplane address = [aaaa:bbbb:cccc:dddd:eeee:ffff:aaaa:bbbb]:49000, fd=3
[SIM] Connection with X-Plane successfully established.
[EEPROM] Loaded '/home/jrh/sitl-eeproms/fw-eeprom.bin' (32768 of 32768 bytes)
[SOCKET] Bind TCP :: port 5760 to UART1
[SOCKET] Bind TCP :: port 5761 to UART2
[SOCKET] aaaa:bbbb:cccc:dddd:eeee:ffff:aaaa:bbbb connected to UART2                   ##<6>##
[SOCKET] aaaa:bbbb:cccc:dddd:eeee:ffff:aaaa:bbbb disconnected from UART2              ##<7>##
```

### Notes

IP addresses obfuscated.

1. Use `--nositl` so no local SITL is started
2. A connection (X-Plane UDP) is instigated from the remote SITL
3. Initialised, user ready to "Arm"
4. RX/TX stats confirm normal operation
5. Start the remote SITL with the `sim` `xp` (X-Plane protocol) and the name (or IP) for the "simulator" (fl2sitl) host (`eeyore`).
6. `fl2sitl` has connected its TX to UART2
7. (some time later). `fl2sitl` disconnected the TX from UART2 as part of its shutdown.

## Other Notes

The INAV SITL runs out of the box on Linux (at least x86_64,ia-32, aarch64, riscv64) as well as FreeBSD and Windows (only tested on amd64).

`fl2sitl` will run on any OS / hardware for which there is a [Golang (cross) compiler](https://gist.github.com/asukakenji/f15ba7e588ac42795f421b48b8aede63).

The INAV SITL requires `gcc` for compilation.

### FAQs

* `fl2sitl` never reaches "Ready to Arm" : With `-verbose 3` you will probably see that the arming flags are stuck on `0x420`, which means "Overload". Your CPU is too weak to run the SITL. This should not happen with the SITLs provided above (`release_6.1.0` from 2023-03-28), now working on 2009 vintage ia32 Intel Atom N270 1.6GHz
* Running a BBL with a mission, WP mode is never reported: Most likely you have failed to upload the mission into the SITL.
* Running a BBL that includes FAILSAFE, the SITL never reports recovery. : Most likely you have not `set failsafe_stick_threshold = 0`. The BBL does not include the recovery stick movement.
