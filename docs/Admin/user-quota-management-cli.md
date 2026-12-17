# Linux EXT4 User Disk Quota Management – Complete Administration Manual

- **Server:** `<server-hostname>`
    
- **Filesystem:** EXT4
    
- **Mount point:** `/home`
    
- **Device:** `/dev/<device>`
    
- **Quota type:** Per-user disk quota
    
- **Default soft limit:** 95 GiB
    
- **Default hard limit:** 100 GiB
    
- **Operating system:**  PS-BOSS / RHEL / AlmaLinux  Linux compatible
    
- **Execution context:** Administrative account with `sudo` privileges
    

## PART 1: INITIAL QUOTA CONFIGURATION

### 1. Objective

Configure individual disk storage limits for Linux users whose home directories are located under `/home`. Each user receives an independent storage allocation.

|**User**|**Home Directory**|**Soft Limit**|**Hard Limit**|
|---|---|---|---|
|`<user1>`|`/home/<user1>`|95 GiB|100 GiB|
|`<user2>`|`/home/<user2>`|95 GiB|100 GiB|
|`<user3>`|`/home/<user3>`|95 GiB|100 GiB|
|`<user4>`|`/home/<user4>`|95 GiB|100 GiB|

The **soft limit** allows temporary overuse during the grace period. The **hard limit** cannot be exceeded.

### 2. Install quota utilities

Install the quota package using `sudo`:

Bash

```shell
sudo dnf install -y quota
```

Verify installation:

Bash

```shell
rpm -q quota
```

### 3. Identify the `/home` filesystem

Check filesystem type and capacity:

Bash

```shell
df -Th /home
```

Check the mount device and options:

Bash

```shell
findmnt -no SOURCE,FSTYPE,OPTIONS /home
```

Expected configuration:

Plaintext

```
/dev/<device> ext4 rw,relatime,quota,usrquota
```

Check the `/etc/fstab` entry:

Bash

```shell
grep -E '[[:space:]]/home[[:space:]]' /etc/fstab
```

Expected entry:

Plaintext

```
UUID=<filesystem-uuid> /home ext4 defaults,usrquota 0 2
```

### 4. Configure user quotas in `/etc/fstab`

Back up the existing configuration:

Bash

```shell
sudo cp -p /etc/fstab /etc/fstab.backup
```

Edit the file:

Bash

```shell
sudo vi /etc/fstab
```

Ensure that the `/home` entry contains `usrquota`. Example:

Plaintext

```
UUID=<filesystem-uuid> /home ext4 defaults,usrquota 0 2
```

Save and exit.

Remount `/home`:

Bash

```shell
sudo mount -o remount /home
```

Verify:

Bash

```shell
findmnt -no SOURCE,FSTYPE,OPTIONS /home
```

Confirm that `usrquota` is present.

### 5. Initialize the quota database

Run:

Bash

```shell
sudo quotacheck -cuvm /home
```

Command options:

- `-c`: Create quota files.
    
- `-u`: Check user quotas.
    
- `-v`: Verbose output.
    
- `-m`: Do not remount the filesystem read-only.
    

This creates the external user quota database:

Plaintext

```
/home/aquota.user
```

Verify:

Bash

```shell
sudo ls -lh /home/aquota.user
```

> **Important:** Run the initial scan during a maintenance window with users logged out and applications stopped from writing to `/home`. If the server uses external quota files, any warning about EXT4 internal quotas being supported is a deprecation warning, not an indication that the external quota setup failed.

### 6. Enable user quota enforcement

Run:

Bash

```shell
sudo quotaon -uv /home
```

Verify:

Bash

```shell
sudo quotaon -p /home
```

Expected output:

Plaintext

```
group quota on /home (/dev/<device>) is off
user quota on /home (/dev/<device>) is on
project quota on /home (/dev/<device>) is off
```

Only user quotas are required for this configuration.

### 7. Apply 100 GiB limits to all existing users

First, review all user accounts whose home directories are under `/home`:

Bash

```shell
getent passwd | awk -F: '$6 ~ /^\/home\// {print $1, $6}'
```

Apply the quota:

Bash

```shell
getent passwd | awk -F: '$6 ~ /^\/home\// && $3 != 0 {print $1}' | while read -r user
do
    if sudo setquota -u "$user" 95G 100G 0 0 /home; then
        echo "SUCCESS: $user"
    else
        echo "FAILED: $user"
    fi
done
```

This assigns a 95 GiB soft limit and 100 GiB hard limit to each selected account. Review the account list before applying, especially if service accounts have home directories under `/home`.

### 8. Verify quota configuration

Display all user quotas:

Bash

```shell
sudo repquota -u /home
```

![ ](../image/disk-quota-list-img1.png)

Check an individual user:

Bash

```shell
quota -u <username>
```

Check overall filesystem capacity:

Bash

```shell
df -h /home
```

Check individual home-directory usage:

Bash

```shell
sudo du -sh /home/<username>
```

## PART 2: INDIVIDUAL USER QUOTA MANAGEMENT

### 9. Set a quota for a particular user

Example: Set a 100 GiB hard limit for `<username>`.

Bash

```shell
sudo setquota -u <username> 95G 100G 0 0 /home
```

Verify:

Bash

```shell
quota -u <username>
```

### 10. Change an existing user's quota

Example: Set a 50 GiB hard limit.

Bash

```shell
sudo setquota -u <username> 45G 50G 0 0 /home
```

Example: Set a 150 GiB hard limit.

Bash

```shell
sudo setquota -u <username> 140G 150G 0 0 /home
```

Verify:

Bash

```shell
quota -u <username>
```

### 11. Remove the limit for a particular user

To remove all storage and inode limits for `<username>`:

Bash

```shell
sudo setquota -u <username> 0 0 0 0 /home
```

This removes the quota limits for `<username>` while keeping quota enforcement enabled for all other users.

Verify:

Bash

```shell
quota -u <username>
```

### 12. Remove quota limits for all users

First, back up the current quota report:

Bash

```shell
sudo repquota -u /home | sudo tee /root/quota-backup-before-removal.txt > /dev/null
```

Review the report:

Bash

```shell
sudo cat /root/quota-backup-before-removal.txt
```

Remove limits for all non-root accounts whose home directories are under `/home`:

Bash

```shell
while IFS=: read -r user _ uid _ _ home _
do
    if [ "$uid" -ne 0 ] && [[ "$home" == /home/* ]]; then
        if sudo setquota -u "$uid" 0 0 0 0 /home; then
            echo "Quota removed for $user"
        else
            echo "FAILED: $user"
        fi
    fi
done < <(getent passwd)
```

Verify:

Bash

```shell
sudo repquota -u /home
```

This removes limits without disabling quota enforcement.

## PART 3: ENABLE OR DISABLE QUOTA ENFORCEMENT

### 13. Temporarily disable user quota enforcement

To disable enforcement for all users on `/home`:

Bash

```shell
sudo quotaoff -u /home
```

Verify:

Bash

```shell
sudo quotaon -p /home
```

Expected:

Plaintext

```
user quota on /home (/dev/<device>) is off
```

Existing quota settings are retained.

### 14. Enable user quota enforcement again

Run:

Bash

```shell
sudo quotaon -u /home
```

Verify:

Bash

```shell
sudo quotaon -p /home
```

Expected:

Plaintext

```
user quota on /home (/dev/<device>) is on
```

> **Important:** Disabling enforcement is different from removing limits. Use `sudo setquota` to remove individual limits and `sudo quotaoff` to disable enforcement for everyone.

## PART 4: NEW USER ACCOUNT MANAGEMENT

### 15. Create a new user with a 100 GiB quota

Example:

Bash

```shell
sudo useradd -m <username>
sudo passwd <username>
```

Assign the quota:

Bash

```shell
sudo setquota -u <username> 95G 100G 0 0 /home
```

Verify:

Bash

```shell
quota -u <username>
```

### 16. Automatically assign quota to newly created users

For automated account provisioning, create a user-management script.

Create the script:

Bash

```shell
sudo vi /usr/local/sbin/create-quota-user.sh
```

Add:

Bash

```shell
#!/bin/bash

if [ "$#" -ne 1 ]; then
    echo "Usage: $0 username"
    exit 1
fi

USER_NAME="$1"

if id "$USER_NAME" >/dev/null 2>&1; then
    echo "User already exists: $USER_NAME"
    exit 1
fi

useradd -m "$USER_NAME" || exit 1

setquota -u "$USER_NAME" 95G 100G 0 0 /home || {
    echo "Failed to configure quota for $USER_NAME"
    exit 1
}

echo "User created successfully: $USER_NAME"
echo "Soft limit: 95 GiB"
echo "Hard limit: 100 GiB"

passwd "$USER_NAME"
```

Set executable permission:

Bash

```shell
sudo chmod 750 /usr/local/sbin/create-quota-user.sh
```

Create users through the script:

Bash

```shell
sudo /usr/local/sbin/create-quota-user.sh <username>
```

This script is intended for normal accounts with home directories under `/home`.

## PART 5: MONITORING AND TROUBLESHOOTING

### 17. Display all user quotas

Bash

```shell
sudo repquota -u /home
```

### 18. Display a particular user's quota

Bash

```shell
quota -u <username>
```

### 19. Check filesystem usage

Bash

```shell
df -h /home
```

### 20. Check individual home-directory usage

Bash

```shell
sudo du -sh /home/<username>
```

### 21. Check quota database

Bash

```shell
sudo ls -lh /home/aquota.user
```

### 22. Check quota enforcement status

Bash

```shell
sudo quotaon -p /home
```

### 23. Troubleshooting: Quota database missing

**Error:**

Plaintext

```
Cannot open quotafile /home/aquota.user
```

**Solution:**

Bash

```shell
sudo quotacheck -cuvm /home
sudo quotaon -uv /home
```

Perform the scan during a maintenance window with filesystem writes stopped.

### 24. Troubleshooting: Quotas are OFF

Check:

Bash

```shell
sudo quotaon -p /home
```

Enable:

Bash

```shell
sudo quotaon -uv /home
```

### 25. Troubleshooting: Quota changes are not reflected

Check the quota report:

Bash

```shell
sudo repquota -u /home
```

Check the individual user:

Bash

```shell
quota -u <username>
```

Check filesystem mount options:

Bash

```shell
findmnt -no SOURCE,FSTYPE,OPTIONS /home
```

## PART 6: QUICK COMMAND REFERENCE

|**Operation**|**Command**|
|---|---|
|Install quota utilities|`sudo dnf install -y quota`|
|Check filesystem|`df -Th /home`|
|Check mount options|`findmnt /home`|
|Initialize quota database|`sudo quotacheck -cuvm /home`|
|Enable user quotas|`sudo quotaon -uv /home`|
|Set 100 GiB limit|`sudo setquota -u <username> 95G 100G 0 0 /home`|
|Set 50 GiB limit|`sudo setquota -u <username> 45G 50G 0 0 /home`|
|Set 150 GiB limit|`sudo setquota -u <username> 140G 150G 0 0 /home`|
|Remove one user's limit|`sudo setquota -u <username> 0 0 0 0 /home`|
|View one user's quota|`quota -u <username>`|
|View all user quotas|`sudo repquota -u /home`|
|Remove all user limits|Use the bulk-removal script in Section 12|
|Disable enforcement|`sudo quotaoff -u /home`|
|Enable enforcement|`sudo quotaon -u /home`|
|Check enforcement status|`sudo quotaon -p /home`|
|Check filesystem usage|`df -h /home`|

## PART 7: IMPORTANT ADMINISTRATIVE NOTES

1. Execute administrative quota commands from an admin account using `sudo`.
    
2. Back up quota reports before bulk changes.
    
3. Do not confuse removing limits with disabling quota enforcement.
    
4. Apply quotas immediately after creating new users.
    
5. Verify all changes using `sudo repquota -u /home`.
    
6. User quotas account for files owned by the user's UID anywhere on the `/home` filesystem, not just files inside their home directory.
    
7. The 95 GiB soft limit is subject to the configured grace period; the 100 GiB hard limit is enforced immediately.
    
8. Do not use `sudo quotacheck` while users or applications are actively modifying `/home` if accurate accounting is required.
    

### EXT4 Internal Quota Migration – Future Maintenance

If the configuration uses external quota files (`/home/aquota.user`) and the kernel reports that EXT4 internal quotas are supported, a future migration is recommended.

- This migration requires a maintenance window, a full backup of quota settings, and an unmounted filesystem.
    
- The migration must be planned separately. Do not run `sudo tune2fs -O quota` on the mounted filesystem or delete the existing quota database before confirming that the new internal quota configuration works.
    

### Final Result

The Linux server supports individual storage limits for existing and newly provisioned users. Administrators can set, modify, remove, disable, enable, and monitor user quotas independently via `sudo`.

_End of Manual – Linux EXT4 User Disk Quota Management_