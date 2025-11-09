# User Management

Adding a user without a password (e.g. for technical users):

    sudo useradd -p '!' username

# Group Management

## Creating Groups
- Command: `groupadd <groupname>`
- Example: `groupadd developers`

## Listing Members of a Group

    getent group <groupname>

## Renaming a Group

    groupmod -n new_name old_name

## Deleting Groups
- Command: `groupdel <groupname>` 
- Example: `groupdel developers`
- Note: Cannot delete a group if it's the primary group of any user

## Adding Users to Groups
- Command: `usermod -aG <groupname> <username>`
- Example: `usermod -aG developers alice`
- The `-a` flag appends to existing groups instead of replacing them
- Can add to multiple groups at once: `usermod -aG group1,group2 username`

## Removing Users from Groups
- Command: `gpasswd -d <username> <groupname>`
- Example: `gpasswd -d alice developers`

## Useful Commands
- List all groups: `getent group`
- Check a user's groups: `groups <username>`
- View group membership: `id <username>`

Would you like me to elaborate on any of these commands or show more examples?

# Assigning Rights

Rights flags:

    4 - read    `r`  (binary: 100)
    2 - write   `w`  (binary: 010)
    1 - execute `x`  (binary: 001)

Order of rights is:

  1. user `u`
  2. group `g`
  3. other `o`

## chmod

Setting full rights:

    chmod 754 [-R] <files>

Modifying (adding or removing) rights:

    chmod u+wg-r [-R] <files>

Recursively setting right differently for files and directories:

    sudo find <dir> -type f -exec chmod 640 {} \;
    sudo find <dir> -type d -exec chmod 750 {} \;

## chgrp

    chgrp <group> [-R] files

# Access Control Lists (ACLs)

## Viewing ACLs

    getfacl <filename>

## Setting ACLs

    setfacl [options] <rule> <filename>`

Options:
  - `-m`: modify/add ACL entry
  - `-x`: remove ACL entry
  - `-b`: remove all ACL entries
  - `-d`: set default ACL (shown as prefix "d:" by getfacl)
  - `-R`: recursive (apply to subdirectories)

## ACL Rule Format
- User rules: `u:<username>:<permissions>`
- Group rules: `g:<groupname>:<permissions>`
- Default rules: `d:u:<username>:<permissions>` (for directories)

## Common Examples
```bash
# Set group rights, both immediately and default rights for the future
sudo setfacl -R -m g:mygroup:rwX <dir>
sudo setfacl -R -d -m g:mygroup:rwX <dir>

# Grant read/write to user
setfacl -m u:alice:rw file.txt

# Grant read-only to group
setfacl -m g:developers:r file.txt

# Remove user ACL
setfacl -x u:alice file.txt

# Set default ACL for new files in directory
setfacl -m d:u:alice:rw directory/

# Remove all ACLs
setfacl -b file.txt

# Recursive ACL on directory
setfacl -R -m g:developers:rx directory/
```

## Permission Notation
- `r`: read (4)
- `w`: write (2)
- `x`: execute (1)
- `X`: execute, but only for directories
- `-`: no permission (0)

## Requirements
- Filesystem must support ACLs (most modern ones do)
- May need to mount with `acl` option
- Package `acl` must be installed

Would you like more specific examples or details about any particular aspect?