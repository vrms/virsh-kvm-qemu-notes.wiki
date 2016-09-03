## make an internal snapshot

**1.) shutdown the related VM**

`$ sudo virsh shutdown [my_domain]`

**2.) make and internal snapshot**

`$ sudo qemu-img snapshot -c sn1 [my_image].qcow2`

**3.) check on the snapshot

`$ sudo qemu-img info [my_image].qcow`

** restart VM**

`$ sudo virsh start [my_domain]`


# Note

you won't see the snapshot with this 

`$ virsh domblklist [my_domain]`
  


