
# set-up usb serial connection with putty @ ubuntu.
sudo putty /dev/ttyUSB0 -serial -sercfg 115200,8,n,1,N

# kernel log off 
* echo 0 > /proc/sys/kernel/printk


# adb
* /etc/systemd/scripts/adb_enables.sh
