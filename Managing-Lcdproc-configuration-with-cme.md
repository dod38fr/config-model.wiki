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

`LCDd.conf` delivered with `lcdproc` provides configuration for *all* available drivers. Since only one driver is enabled in your configuration (most of the time), most of these configurations are considered valid by `cme`. So `cme` will complain:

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

The solution is to use `-force` option so these configuration for unused driver is ignored:
```
$ sudo cme check lcdproc -force
loading data
checking data
check done
```

### How to fix the configuration issues

`cme` provides a way to fix your configuration file: `sudo cme fix lcdproc -force`.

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


