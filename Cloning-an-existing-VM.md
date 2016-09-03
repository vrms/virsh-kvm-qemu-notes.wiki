##cloning a VM

`virt-clone --original=[original_domain] \  
--auto-clone`

_clones [original_domain] VM and auto-generates a new name (disk image as well as all related config files)_  
  
`virt-clone --original=[original_domain] \  
--name=[clone_name] \  
--file=/path\to\[clone_name].img`

_clones **[original_domain]** VM and under new name **[clone_name]** (disk image & config files)_



##converting a disk image with `qemu-img convert`

`qemu-img convert original_image.vmdk \  
-O qcow2 cloned_image.qcow`