Welcome to the nopsys wiki! Here we expect to document some nopsys tricks.

### Copying files to and from image files

If you download a release of a hard disk you will have a .vmdk file in the zip. You can read and write to it with cli tools. First thing to do is to convert it to a raw image file:

    $ qemu-img convert -f vmdk -O raw nopsys.vmdk nopsys.raw

then you will need to access the fat partition inside the disk. Parted can give you information about the partitions, we take the output to get the offset of the one we are interested in:

    $ parted nopsys.raw unit b print | tail -2 | head -1 | cut -f 1 --delimit="B" | cut -c 9-
    2097152

we make a new file with only that partition:
    $ dd if=nopsys.raw of=fat.raw bs=512 skip=$((2097152/512))  #the start of the fat partition

finally, we can access the fat filesystem:

    mdir -i fat.raw ::
    mcopy -i fat.raw ::nopsys.kernel nopsys.kernel
