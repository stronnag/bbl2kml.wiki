## Sample Configuration File

There is a sample `flightlog2kml` / `fl2mqtt` / `fl2ltm` sample configuration file below. This may be used as a template for your own file, located as (OS dependent):

* `~/.config/fl2x/config.json`  (Most OS)
* `%APPDATA%\fl2x\config.json`  (Microsoft Windows)  

```
{
   "blackbox-decode" : "blackbox_decode",
   "blt-vers" : 2,
   "dms" : false,
   "efficiency" : false,
   "extrude" : false,
   "gradient" : "",
   "home-alt" : -999999,
   "kml" : false,
   "outdir" : "",
   "rssi" : false,
   "split-time" : 120,
   "type" : 0,
   "visibility" : 0,
   "max-wp" : 120
}
```

The above values are the defaults; there's no need to include them unless you need to change them. If you'd also like a colour-coded efficiency plot, set   `efficiency` to `true`. All the options (and defaults) can be seen by `flightlog2kml --help`.
  

Notes:

* Essentially  "key" : value pairs, where the key is command line option.
* Not all CLI options are taken from the configuration file (i.e. log format or application dependent values are not included)
* Unrecognised values are ignored, so you could have a line such as:
  `"comment" : "updated 2021-03-21 to show default values",` ; such additions must be syntactically correct though.
* The value for `home-alt` is a sentinel that indicates "not defined" (as 0 is a perfectly valid value).
* The file must be syntactically correct JSON; the applications will warn of syntax errors
* Common Errors:
  - Not quoting or unbalanced quotes on the key names
  - Missing comma after a (not final) entry
  - Comma after the final entry
  - Missing curly bracket(s)

### Windows Path

In order to have a sane setup for Windows drag and drop for both `blackbox_decode` and `flightlog2kml`, one strategy might be to have the required applications in a single directory, for example, `C:\Users\win11\fl2x\bin` (i.e. the user name is `win11`). 

In order that `blackbox_decode` is found by `flightlog2kml` regardless of how it is invoked (d'n'd, command line etc.), then set the location in the configuration file,  `%APPDATA%\fl2x\config.json`, either using escaped Windows back-slashes or POSIX slashes (Windows accepts either).

Windows Path separator
```
{
 "blackbox-decode" : "C:\\Users\\win11\\fl2x\\bin\\blackbox_decode.exe"
}
```
or

POSIX Path separator
```
{
 "blackbox-decode" : "/Users/win11/fl2x/bin/blackbox_decode.exe"
}
```

 
