**Note:** These steps are for DSM 6 (and DSM 7 with DSM 6 style "Classic RAID with a single volume" - i.e. No output from sudo lvs)

## How Synology Support repairs RAID for DSM 6

1. Backup your data first!

2. Run `cat /proc/mdstat` to check what your device names are: `/dev/md#` and `/dev/sda#` or `/dev/sata#` or `/dev/nvme#` 

3. Run the following commands:

   `sudo synospace --stop-all-spaces`

   `sudo syno_poweroff_task -d`

   `sudo mdadm -Sf /dev/md4`  # Replace md4 with correct md number

   `sudo mdadm -AfR /dev/md4 /dev/nvme2`  # Replace md4 with correct md number and nvme2 with correct nvme number

## How to repair RAID for DSM 7 with Classic RAID

1. Backup your data first!

2. Run `sudo lvs`.
  - If there's no output from the lvs command you can continue.
  - If there is an output from the lvs command STOP - these steps are NOT for you.

3. Run `cat /proc/mdstat` to check what your device names are: `/dev/md#` and `/dev/sda#` or `/dev/sata#` or `/dev/nvme#` 

4. Run the following commands:

   `sudo synospace --stop-all-spaces`

   `sudo synopoweroff -d`

   `sudo mdadm -Sf /dev/md4`  # Replace md4 with correct md number

   `sudo mdadm -AfR /dev/md4 /dev/nvme2`  # Replace md4 with correct md number and nvme2 with correct nvme number
