I solved this problem by downloading the OTA image from <https://github.com/quintenvandamme/nothing_archive?tab=readme-ov-file#android-14-2>, the 3GB one and extract the around 60MB boot.img from the downloaded zip file using
`payload-dumper-go -p boot payload.bin` and then use
`./fastboot flash boot boot.img`
to restore the boot.img file and then ./fastboot reboot. Now it worked.
