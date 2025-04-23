# @mikegoelzer's `openFPGALoader` Fork Notes

I created this fork of `openFPGALoader` to add support for my custom FPGA board, called `gcm`.  It makes three modifications:

  - Adds a new `ft4232_b` cable that uses the `B` interface on the FT4232H and also sets BDBUS4 low.  

    BDBUS4 is an active low chip select for the SPI boot flash, so it needs to be both an output (0x1b) and always low (0x00).  See [`src/cable.hpp#L116`](../blob/master/src/cable.hpp#L116).

    <img width="800" alt="Screenshot 2025-04-23 at 6 41 54 AM" src="https://github.com/user-attachments/assets/564a6005-4ce8-423f-9bfd-528250008673" />

  - Adds a new board `gcm_jtag` to program the FPGA.  See [`src/board.hpp#L162`](../blob/master/src/board.hpp#L162).

    This could also have been handled with just the default `--cable=ft4232` on the command line.

  - Adds a new board `gcm_bootflash` to program the SPI boot flash based on the new `ft4232_b` cable type added above.  See [`src/board.hpp#L163-166`](../blob/master/src/board.hpp#L163-L166)

## Build

```
sudo apt-get install libftdi1-2 libftdi1-dev libhidapi-hidraw0 libhidapi-dev libudev-dev cmake pkg-config make g++
git clone git@github.com:mikegoelzer/openFPGALoader.git
cd openFPGALoader
mkdir build
cd build
cmake ../
make
sudo make install
```

This installs the binary to `/usr/local/bin/openFPGALoader`; make sure no other copy is in your $PATH.

## Usage

See explanation of how to use this in [github.com/mikegoelzer/ecp5-first-steps/tree/main/my-designs/gcm-demo/README.md](https://github.com/mikegoelzer/ecp5-first-steps/tree/main/my-designs/gcm-demo/README.md)