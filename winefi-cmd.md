# Windows EFI Partition Management – DiskPart Commands

Reference for assigning a temporary drive letter to an EFI/System partition, inspecting its directory structure, locating a folder, and safely removing the temporary drive letter using Windows DiskPart.

### Overview
Windows normally hides EFI System Partitions from File Explorer because they do not have an assigned drive letter.
DiskPart can temporarily assign a drive letter, allowing administrators to inspect the partition through Command Prompt.
This guide demonstrates the process using `Z:` as the temporary drive letter.

>[!Important]
> Identify the correct disk and partition before executing any modification commands.


### 1. Select Disk and Assign Drive Letter
Open Command Prompt as Administrator and execute:
```sh
# Opens the DiskPart utility
diskpart

# Displays available physical disks
list disk

# Selects Disk 0
select disk 0

# Displays partitions on the selected disk
list partition

# Selects Partition 1
select partition 1

# Assigns Z: to the selected partition
assign letter=Z

# Exits DiskPart
exit
```

> [!Note]
> **Disk 0** and **Partition 1** are examples, verify the correct partition before using these commands.


### 2. Access the Assigned Partition & Locate the Folder
Switch to the newly assigned drive:
```sh
# switches to the assigned partition.
cd Z:

# Lists directory contents.
dir 

# Navigate into the EFI directory
cd EFI
dir

# To search the entire Z: partition for files and folders containing the name <foldername>
dir Z:\ /s /b | findstr /i "foldername"
```
If the search returns no results, no matching name was found on the accessible `Z:` volume.


### 3. Remove the Folder
> [!Important]
> Only perform this step after confirming the exact folder path and verifying that it is safe to delete.

For example, if the target folder is located at `Z:\EFI\foldername`:
```sh
# changes the current directory and drive.
cd /d Z:\EFI

# verifies the directory contents.
dir

# removes the specified directory and its contents.
rmdir /S foldername
```
Windows may ask for confirmation before deleting the directory.

> [!Warning]
> This operation permanently deletes the target directory and its contents. Do not execute it against an EFI or boot-related folder unless you fully understand its purpose.


### 4. Remove the Assigned Drive Letter

After completing the inspection, remove the temporary drive letter.
```sh
# Opens DiskPart
diskpart

# Lists available volumes
list volume

# Selects the volume currently assigned Z
select volume Z

# Removes the Z: drive letter
remove letter=Z

# Exits DiskPart
exit
```
> [!Note]
> Removing the drive letter does not delete, format, or repartition the volume.
