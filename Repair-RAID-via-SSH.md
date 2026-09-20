**Note:** These steps are for DSM 6 (and DSM 7 with DSM 6 style "Classic RAID with a single volume" - i.e. No output from sudo lvs)

## How Synology Support repairs RAID

1. Backup your data first!

2. Run `cat /proc/mdstat` to check what your device names are: `/dev/md#` and `/dev/sda#` or `/dev/sata#` or `/dev/nvme#` 

3. Run the following commands:

   `sudo synospace --stop-all-spaces`

   `sudo syno_poweroff_task -d`  # For DSM 7 use: sudo synopoweroff -d

   `sudo mdadm -Sf /dev/md4`  # Replace md4 with correct md number

   `sudo mdadm -AfR /dev/md4 /dev/nvme2`  # Replace md4 with correct md number and nvme2 with correct nvme number
