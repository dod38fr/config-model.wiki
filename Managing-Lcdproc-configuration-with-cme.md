## Installation
### Debian/Ubuntu

On Debian/Ubuntu:

    apt-get install libconfig-model-lcdproc-perl

To get the optional graphical interface, add:

    apt-get install libconfig-model-tkui-perl

### Others

Run

    cpanm Config::Model::LcdProc
    cpanm Config::Model::TkUI

## Checking your configuration

### Usual case

Since `/etc/LCDd.conf` is owned by root, using `sudo` is necessary. 

Most of the time, running `sudo cme check lcdproc` is enough to check your configuration. If all is well, `cme` will show:
```
$ sudo cme check lcdproc
loading data
checking data
check done
```
### Checking configuration the first time

`LCDd.conf` delivered with `lcdproc` provides a configuration for *all* available drivers. `cme` will consider valid only the configuration enabled in `server` section. So `cme` will complain about the file provided by `lcdproc`:

```
$ sudo cme check lcdproc
loading data
Configuration item 'LCDd' (class LCDd) has a Load data structure (perl) error:
        load_data: tried to load hidden element 'CFontz' with
$wrong data = {
                'OffBrightness' => '0',
                'Brightness' => '1000',
                'Size' => '20x4',
                'NewFirmware' => 'no',
                'Reboot' => 'no',
                'Device' => '/dev/ttyS0',
                'Contrast' => '350',
                'Speed' => '9600'
              };
```

The solution is to use `-force` option so the configuration for unused driver is ignored:
```
$ sudo cme check lcdproc -force
loading data
checking data
check done
```

### How to fix the configuration issues

To avoid using `-force`, you can choose to edit `LCDd.conf` and remove the unused configuration. Or you can run `sudo cme fix lcdproc -force`.

Then, a check will succeed without `-force` option:
```
$ sudo cme check lcdproc 
loading data
checking data
check done
```


## Graphical interface

## Term interface

## common tasks with the command line


