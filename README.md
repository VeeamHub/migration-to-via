# Migration to VIA
Field scripts for moving an existing Veeam Backup infrastructure to the Veeam Infrastructure Appliance (VIA). Unofficial, not supported by Veeam.

## Migration procedure

> **Unofficial.** Veeam does not yet offer a native migration from a Linux server you built yourself
> (BYOL) to Veeam Infrastructure Appliance. This is a field workaround. Test it in a lab first.

The procedure moves a Linux server that hosts any backup infrastructure role supported by Veeam
Infrastructure Appliance, including Hardened Repository, from a regular Linux distribution to Veeam
Infrastructure Appliance **without copying the backups**: the data devices stay the same and only
the operating system is replaced.

`change-repo-ownership.sh` is required only for a Hardened Repository or for a Linux repository
with immutability enabled (governance mode). For any other role, skip step 2.

### What can be moved
- XFS directly on a data disk (no LVM)
- XFS on one LVM logical volume, built on one or several disks

### What cannot be moved
- A repository on the system disk: the reinstall wipes that disk
- File systems other than XFS (ext4, ext3, Btrfs and others)
- A volume group that holds several logical volumes

### Steps
1. **Prepare** (Linux server and VBR). Check the disk layout, disable the jobs that target the
   repository, back up the VBR configuration, and record the disks, mounts, repositories, SOBR
   extents and the jobs that use them.
2. **Change ownership** (Linux server; Hardened Repository or Linux repository with immutability
   enabled only). Run `change-repo-ownership.sh` on the repository to hand the files to the
   appliance service accounts (default `411:510`). After this step VBR cannot use the repository
   until the migration is complete.
3. **Reinstall** (same server). Detach the data disks, keeping only the system disk, and install
   Veeam Infrastructure Appliance with **Single Disk Deployment**. With this option the installer
   formats all local disks connected to the host, so the data disks must be detached. Then
   complete the initial configuration.
   - [Installing Veeam Infrastructure Appliance with ISO](https://helpcenter.veeam.com/docs/vbr/userguide/linux_infrastructure_appliance_install.html)
   - [Step 2. Select Deployment Type](https://helpcenter.veeam.com/docs/vbr/userguide/jeos_install_select_product.html) (Single-Disk Deployment)
   - [Step 5. Select Appliance Role](https://helpcenter.veeam.com/docs/vbr/userguide/select_appliance_type.html)
   - [Using Veeam Infrastructure Appliance as Hardened Repository](https://helpcenter.veeam.com/docs/vbr/userguide/hardened_repository_appliance_prepare.html)
4. **Mount the devices** (Host Management Console). Reattach the data disks and add them under
   **Storage**. The disks of one LVM volume must be selected together.
   - [Managing Storage](https://helpcenter.veeam.com/docs/vbr/userguide/hmc_manage_storage.html)
5. **Reconnect** (VBR console). Add the appliance and create a repository on the new path, then:
   - **Add the appliance:**
     - [Adding Veeam Infrastructure Appliances](https://helpcenter.veeam.com/docs/vbr/userguide/adding_via.html)
     - [Adding Veeam Infrastructure Appliances Using Web UI](https://helpcenter.veeam.com/docs/vbr/userguide/adding_via_web.html)
   - **Scale-out backup repository:** add the new extent and remove the old one at the same time,
     then rescan the SOBR.
     - [Extending Scale-Out Repositories](https://helpcenter.veeam.com/docs/vbr/userguide/sobr_add_extent.html)
     - [Removing Performance Extents from Scale-Out Repositories](https://helpcenter.veeam.com/docs/vbr/userguide/sobr_remove_extent.html)
     - [Rescanning Scale-Out Repositories](https://helpcenter.veeam.com/docs/vbr/userguide/sobr_rescan.html)
   - **Standalone repository:** import the backups and map the jobs to them. NAS backups need one
     extra step: detach them from the original job first.
     - VM backup jobs: [Step 6. Specify Backup Storage Settings](https://helpcenter.veeam.com/docs/vbr/userguide/backup_job_storage_vm.html) (**Map backup**)
     - NAS backup jobs: [Detaching Unstructured Data Backups from Jobs](https://helpcenter.veeam.com/docs/vbr/userguide/unstructured_data_backup_detach_from_jobs.html),
       then [Step 4. Specify Backup Repository Settings](https://helpcenter.veeam.com/docs/vbr/userguide/file_share_backup_job_storage.html) (**Map backup**)

   Re-enable the jobs.

Only the start of the path changes:

    old: /data/repo1/backups1
    new: /var/lib/veeam/veeam_storages/repo1/backups1

**Note:** if the mount point is also the repository root directory, change the owner of that
directory to `veeam-usr-transport:veeam-grp-backup` manually.

## Using change-repo-ownership.sh

Use the script only when the source is a Hardened Repository or a Linux repository with
immutability enabled (governance mode). Other roles do not need it.

The script re-owns every object **inside** the given directory, recursively. The directory itself
is not changed.

| Object | Action |
|---|---|
| Mutable file or folder | Change the owner to `411:510` and keep the permissions |
| Immutable, owned by `root:root` | Leave it as it is |
| Immutable, any other owner | Unlock (`chattr -i`), change the owner, lock again (`chattr +i`) |
| Folder with the setgid bit | Clear the bit (`chmod g-s`) |

Extended attributes are never touched. If `chown` strips a setuid or setgid bit from a file, the
script restores it.

### Requirements
- Run as root (a dry run does not need root)
- bash, GNU findutils and coreutils, e2fsprogs (`lsattr`, `chattr`)

### Usage

    ./change-repo-ownership.sh [options] <path_to_repo>

| Option | Description |
|---|---|
| `-n` | Dry run: report what would be done and change nothing |
| `-o UID:GID` | Target owner, numeric. Default: `411:510` |
| `-a` | Also clear and restore the append-only flag (`chattr +a`), which blocks `chown` just like `+i`. Without `-a`, an append-only object is reported as an error and left untouched |
| `-x` | Do not descend into other file systems |
| `-v` | Verbose: also log objects that need no change |
| `-q` | Quiet: print only the summary and errors |
| `-h` | Show help |

Always start with a dry run, check the output, then run it for real:

    ./change-repo-ownership.sh -n /data/repo1     # dry run, nothing is changed
    ./change-repo-ownership.sh /data/repo1        # run as root

### Output and exit status
When it finishes, the script prints a summary with the counts of objects examined, mutable objects
re-owned, immutable objects unlocked/re-owned/relocked, immutable `root:root` objects left untouched,
objects already owned by the target, folders with setgid cleared, objects without inode-flag support
(symbolic links, FIFOs) and errors.

If the immutable or append-only flag could not be put back on an object, the summary lists the
exact `chattr` commands to re-apply it by hand. Run them before you continue.

| Exit status | Meaning |
|---|---|
| `0` | Success |
| `1` | At least one object could not be processed (see the errors in the output) |
| `2` | Invalid arguments, missing tool, not run as root or invalid path. Nothing was changed |

## Documentation

This procedure is a manual workaround for moving the backup infrastructure roles of a Linux server
you built yourself onto a Veeam Infrastructure Appliance. It is not an official migration path. The supported way to move backups to a new repository is Backup Move, which copies the data
over the network.

### Hardened repository and immutability
- [Hardened Repository](https://helpcenter.veeam.com/docs/vbr/userguide/hardened_repository.html)
- [Requirements and Limitations](https://helpcenter.veeam.com/docs/vbr/userguide/hardened_repository_limitations.html)

### Supported alternative
- [Backup Move](https://helpcenter.veeam.com/docs/vbr/userguide/backup_moving.html): moves backups
  to another repository over the network, so you don't reuse the existing disk

## ✍ Contributions

We welcome contributions from the community! We encourage you to create [issues](../../issues/new/choose) for Bugs & Feature Requests and submit Pull Requests for adding/updating scripts. For more detailed information, refer to our [Contributing Guide](CONTRIBUTING.md).

## 🤝🏾 License

* [MIT License](LICENSE)

## 🤔 Questions

If you have any questions or something is unclear, please don't hesitate to [create an issue](../../issues/new/choose) and let us know!
