WORK IN PROGRESS - DO NOT TRY

1. Generate the AVB keys
```
cd ~/android/lineage-23
mkdir .release-keys
cd .release-keys
openssl genrsa -out avbkey_rsa2048.pem 2048
openssl genrsa -out avbkey_rsa4096.pem 4096
```
2. Tell the build system to use your generated keys (replace _arian_ by your user of course)
```
export AVB_RSA4096_KEY_PATH=.release-keys/avbkey_rsa4096.pem
export AVB_RSA2048_KEY_PATH=.release-keys/avbkey_rsa2048.pem
```
3. Run your build as usual (and preferably sign it according to https://wiki.lineageos.org/signing_builds)
4. Make your device accept `vbmeta.img` signed with your key
```
avbtool extract_public_key --key .release-keys/avbkey_rsa4096.pem --output pkmd.bin
fastboot flash avb_custom_key pkmd.bin
```
5. Flash your built ROM and explicity `fastboot flash vbmeta out/target/product/FP6/vbmeta.img`
6. Make sure your ROM boots and works as expected, then reboot to bootloader
7. Verify your generated vbmeta.img
<details>
  <summary>details</summary>

* The checksum of the public key should be the one of your generated key:
```
$ avbtool info_image --image out/target/product/FP6/vbmeta.img
[...]
Public key (sha1):        aa50fd09831b515b5fcafb855476ef479630ccf9
[...]
$ sha1sum pkmd.bin 
aa50fd09831b515b5fcafb855476ef479630ccf9  pkmd.bin
```
* The rollback index locations should match stock and the indices should be equal or higher (note that only init_boot, boot, recovery and vbmeta_system have rollback indices, for example on `FP6.QREL.15.91.0`:
```
$ avbtool info_image --image ~/android/vendor/sm8650/FP6/images/vbmeta_system.img 
[...]
Rollback Index:           1746403200
```
You can translate that timestamp to a readable one like this:
```
$ date -d @1751673600
Sat  5 Jul 02:00:00 CEST 2025
```
It usually is the security patch level of the stock ROM in GMT timezone.
</details>

8. Make sure your device is unlockable in case something goes wrong
```
$ fastboot flashing get_unlock_ability
(bootloader) get_unlock_ability: 1
OKAY [  0.001s]
Finished. Total time: 0.001s
```
9. Lock the bootloader
```
fastboot flashing lock
```
