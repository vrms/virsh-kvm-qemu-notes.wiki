##cloning a VM

`virt-clone --original=[original_domain] --auto-clone`

_clones the [original_domain] VM and auto-generates a new name (disk image as well as all related config files)_


##converting a disk image with `qemu-img convert`

`qemu-img convert original_image.vmdk -O qcow2 cloned_image.qcow`