lsusb

sudo nano /etc/udev/rules.d/99-gps.rules

SUBSYSTEM=="tty", ATTRS{idVendor}=="vendor_id", ATTRS{idProduct}=="product_id", GROUP="dialout", MODE="0666"

sudo udevadm control --reload-rules


