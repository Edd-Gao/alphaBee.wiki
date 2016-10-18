##get the PX4 firmware

```bash
$ git clone https://github.com/PX4/Firmware.git
$ cd Firmware
$ git submodule init
$ git submodule update
$ git checkout v1.4.4 -b v1.4.4
$ make posix_sitl_default
```

##get the source code
```bash
$ git clone https://github.com/gaochangyu/alphaBee.git
$ cd alphaBee
$ git submodule init
$ git submodule update
```
