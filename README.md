# X88-mini
Debian Bookworm for X88-mini TV box

(ARM 64-bit Rockchip RK3528 4-core processor, 4Gb RAM, 32 or 64 GB storage area)

Copy image to SD card

dd if=sd-image.bin of=/dev/XXXX status=progress

Insert SD-card to X88-mini TV box, connect it to LAN (DHCP is required), reboot.
Search for new IP address at LAN, login into:

ssh user@XX.XX.XX.XX

Default user: "user"
Default password: "secret"
Root password: "secret"

Follow INSTALL intructions.

No terminal! SSH only.
You can install X-window/Wayland environment, but GPU is not good enought...
