Welcome to the Synology_Data_Scrub_Status wiki!

Currently going through testing of the script. 

Successfully tested
* RAID5 storage pool
   1. 1 volume (BTRFS)
   2. 2 volume (both BTRFS)
   3. 3 volume (volume1=BTRFS, volume2=EXT4, volume3-BTRFS)

* currently testing SHR
SHR will create both raid5/6 and raid 1 arrays. realized synology does not scrub raid0, raid1, or raid10. updating the script's logic to account for this and mark the arrays accordingly 
right now SHR array has one BTRFS volume. will test again with two volumes and three volumes, both BTRFS and EXT4. 