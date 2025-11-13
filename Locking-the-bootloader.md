1. Generate the AVB keys
```
cd ~/android/release-keys
openssl genrsa -out avbkey_rsa2048.pem 2048
openssl genrsa -out avbkey_rsa4096.pem 4096
```
2. Tell the build system to use your generated keys (replace _arian_ by your user of course)
```
export AVB_RSA4096_KEY_PATH=/home/arian/android/release-keys/avbkey_rsa4096.pem
export AVB_RSA2048_KEY_PATH=/home/arian/android/release-keys/avbkey_rsa2048.pem
```
3. Run your build as usual (and preferably sign it according to https://wiki.lineageos.org/signing_builds)
4. Make your device accept vbmeta.img signed with your key
```
avbtool extract_public_key --key ~/android/release-keys/avbkey_rsa4096.pem --output pkmd.bin
fastboot flash avb_custom_key pkmd.bin
```
5. Flash your built ROM
6. Make sure your ROM boots and works as expected, then reboot to bootloader
7. Make sure your device is unlockable in case something goes wrong
```
$ fastboot flashing get_unlock_ability
(bootloader) get_unlock_ability: 1
OKAY [  0.001s]
Finished. Total time: 0.001s
```
8. Lock the bootloader
```
fastboot flashing lock
```
