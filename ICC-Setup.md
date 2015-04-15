Install linux: https://github.com/RIVeR-Lab/walrus/wiki/Minimal-Linux-Install
Follow setup image and install drivers here: http://www.intel.com/content/dam/www/public/us/en/documents/guides/bkm-installing-ubunto-os-on-de2i-150-board-guide.pdf


Follow instructions in section 3-2 (Configuring the Cyclone IV GX FPGA) of the DE2i-150 User Manual
Follow Configuring the EPCS64 in AS Mode to save to flash so it remains after reset

- Generate .sof file
- Convert to .pof
    - Open File > Convert Programming File
    - Select Configuration device: EPCS64
    - Select SOF Data
    - Select Add File and add your .sof file
    - Select Generate
- Set SW19 to PROG
- Upload .pof file using AS mode