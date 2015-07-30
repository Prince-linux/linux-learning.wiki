# /etc/fstab    
  The  file fstab contains descriptive information about the various file systems.  fstab is only read by programs, and not written; it is  the  duty  of the  system  administrator  to properly create and maintain this file.  
         
Each filesystem is described on a separate line; fields on each  line  are  separated  by tabs or spaces.  Lines starting with '#' are comments, blank lines are ignored. The order of records in fstab  is  important  because  fsck(8), mount(8),  and  umount(8)  sequentially  iterate  through  fstab doing their thing. 

Run this in the terminal cat /etc/fstab (This may differ from what is on your machine).

- # /etc/fstab: static file system information.
- #
- # Use 'blkid' to print the universally unique identifier for a
- # device; this may be used with UUID= as a more robust way to name devices
- # that works even if disks are added and removed. See fstab(5).
- #
- # <file system> <mount point>   <type>  <options>       <dump>  <pass>
- # / was on /dev/sda1 during installation
- UUID=78490ed3-dda4-4515-b53e-6c63f3cc5aad /               ext4    errors=remount-ro 0       1
- # /media/backup was on /dev/sda3 during installation
- UUID=91fee0b8-a321-4605-9167-45c3d2fa19d0 /media/backup   ext4    defaults        0       2
- # swap was on /dev/sda2 during installation
- UUID=8933bb72-3dbb-4b13-87fa-ed5149429bbb none            swap    sw              0       0
- /dev/sr0        /media/cdrom0   udf,iso9660 user,noauto     0       0
- /dev/sdb1       /media/usb0     auto    rw,user,noauto  0       0                          

# FIRST FIELD
The first field (fs spec) describes the block special device or remote filesystem to be mounted.                                                                                                            

## SECOND FIELD
The second field (fs file) describes  the mount point for the filesystem.  For swap partitions, this field should be specified as `none'. If the name  of the mount point contains spaces these can be escaped as `\040'.

### THIRD FIELD
The third field (fs_vfstype) describes the type of the filesystem.  Linux supports lots of filesystem types, such as  adfs,  affs,  autofs,  coda,  coherent, cramfs,  devpts,  efs,  ext2,  ext3,  hfs, hpfs, iso9660, jfs, minix, msdos, ncpfs, nfs, ntfs, proc, qnx4, reiserfs,  romfs,  smbfs,  sysv, tmpfs,  udf,  ufs, umsdos, vfat, xenix, xfs, and possibly others.

#### FOURTH FIELD
The fourth field (fs_mntops) describes the mount options associated with the filesystem.
It is formatted as a comma separated list of options.  It contains at least  the  type  of mount plus any additional options appropriate to the  filesystem  type.

##### FIFTH FIELD
The fifth field (fs_freq) used for these file-systems by the dump(8) command to determine which filesystems need to be dumped.  If the fifth field is not  present,  a  value of zero is returned and dump will assume that the filesystem does not need to be dumped.

###### SIXTH FIELD
 The sixth field (fs_passno) used by the fsck(8) program to determine the  order  in which filesystem checks are done at reboot time.  The root filesystem should be specified with a fs_passno  of  1,  and  other  file-systems should  have  a  fs_passno  of 2. File-systems within a drive will be checked sequentially, but filesystems on  different  drives  will  be checked  at  the  same  time  to utilize parallelism available in the hardware. If the sixth field is not present or zero, a value of zero is returned and fsck will assume that the filesystem does not need to be checked. On my machine there wasn't any sixth field.



