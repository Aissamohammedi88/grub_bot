# grub_bot
omniboot.iso (~64 Mo) ├── El Torito BIOS      boot/grub/i386-pc/eltorito.img   (grub-mkimage i386-pc-eltorito) ├── MBR hybride         boot_hybrid.img de GRUB          (xorriso --grub2-mbr) ├── Partition EFI       efi.img (FAT) → efi/boot/bootx64.efi  (grub-mkimage x86_64-efi) ├── boot/grub/          grub.cfg + omniboot-*.cfg + modules   
