# The VFS: Superblocks, Inodes, Dentries and Files

## 1. The structures for one open file

![The structures for /home/alice/work/test.txt opened by cat as fd 3, each with real field names and what they hold. struct task_struct of cat: files, its table of open files. struct fdtable: fd[0] to fd[2] the terminal, fd[3] test.txt. struct file: f_pos 4096, how far cat has read; f_flags O_RDONLY; f_path.dentry, the name it was opened by; f_path.mnt, the mount of /; f_inode, the file itself; f_op, xfs's functions. struct dentry: d_name "test.txt", one name only; d_parent, the address of the dentry of work, whose parents are alice, home and /; d_inode, the file the name leads to; d_sb, the file system. The name is stored on the disk in the directory work, whose data lists test.txt → 524311. struct inode 524311: i_ino, i_mode regular file rw-r--r--, i_uid 1000 (alice), i_size 10240, i_nlink 1, i_sb, i_mapping, i_op and i_fop; there is no field for the name. struct super_block: s_type xfs, s_bdev nvme0n1p1, s_blocksize 4096, s_root the dentry of /, s_op. struct address_space: host, i_pages, the file's pages in RAM. Above them, the five dentries /, home, alice, work and test.txt, each pointing to its parent and to its inode: 2, 131073, 262145 and 393217, directories, and 524311, the file](img/vfs-structs-plain.svg)
| Structure | What it is | In this example | Defined in |
| --- | --- | --- | --- |
| `struct fdtable` | A process's table of open files, reached by `task_struct->files->fdt`. `fd[n]` points to the `struct file` of fd n. | cat's table; this open uses `fd[3]` | [include/linux/fdtable.h](https://github.com/torvalds/linux/blob/master/include/linux/fdtable.h) |
| `struct file` | One `open()` of a file: how far the program has read (`f_pos`), how it was opened, and which dentry and inode it uses. `f_path` is not a pointer but a `struct path` inside the file, with two pointers, `mnt` and `dentry`; `/proc/PID/fd` shows the path from it. `f_inode` is copied from `f_path.dentry->d_inode` at `open()`. | one, for this `open()` | [include/linux/fs.h](https://github.com/torvalds/linux/blob/master/include/linux/fs.h) |
| `struct dentry` | One name in a directory. It points to the dentry of its parent directory and to the inode the name leads to; for a name that does not exist, `d_inode` is `NULL` (a negative dentry). | five, one for each name: `/`, `home`, `alice`, `work`, `test.txt` (see 1.1) | [include/linux/dcache.h](https://github.com/torvalds/linux/blob/master/include/linux/dcache.h) |
| `struct inode` | One file or directory: its type, permissions, owner, size and where its data is. It has no name. `i_ino` is unique only within one file system, so a file is identified by the superblock and `i_ino` together (`Device` and `Inode` in `stat`). | five, one for each dentry | [include/linux/fs.h](https://github.com/torvalds/linux/blob/master/include/linux/fs.h) |
| `struct super_block` | One mounted file system: its type, its disk and its root directory. | one: the xfs on `nvme0n1p1` mounted at `/`, which holds all five names | [include/linux/fs/super_types.h](https://github.com/torvalds/linux/blob/master/include/linux/fs/super_types.h) |
| `struct vfsmount` | One mount, part of a `struct mount`; `f_path.mnt` points to it. A bind mount is a second mount of the same superblock. | the mount of `/` | [include/linux/mount.h](https://github.com/torvalds/linux/blob/master/include/linux/mount.h), [fs/mount.h](https://github.com/torvalds/linux/blob/master/fs/mount.h) |
The fields in the picture are a selection; the real structures have many more.

<details>
<summary>How xfs adds its own data to the inode and the superblock</summary>
xfs embeds the VFS inode in its own structure:
```c
/* fs/xfs/xfs_inode.h */
struct xfs_inode {
	...
	struct inode i_vnode;	/* embedded VFS inode */
	...
};
```

`xfs_inode_alloc()` ([fs/xfs/xfs_icache.c](https://github.com/torvalds/linux/blob/master/fs/xfs/xfs_icache.c)) allocates a whole `xfs_inode`, and `VFS_I()` and `XFS_I()` move between the outer structure and its `i_vnode` (`XFS_I()` with `container_of()`). The superblock points the other way: `s_fs_info` leads to xfs's `struct xfs_mount` (`XFS_M()`). The formats on the disk, `struct xfs_dinode` for an inode and `struct xfs_dsb` for the superblock, are in [fs/xfs/libxfs/xfs_format.h](https://github.com/torvalds/linux/blob/master/fs/xfs/libxfs/xfs_format.h).

</details>

### 1.1 How open() walks a path

`open()` looks a path up from left to right, one name at a time, for any kind of file. Only the starting point depends on the kind of path. `read()` takes no path, only the fd, so the walk happens once, in `open()`.

#### 1.1.1 An absolute path

`open("/home/alice/work/test.txt")`:

1. The path starts with `/`, so the walk starts at the process's root directory (`task_struct->fs->root`), the dentry of `/`.
2. It looks up `home` in `/`: first in the dentry cache, and only if it is not there, in the directory's data on the disk. It also checks that the process may search `/` (the `x` permission of a directory).
3. It does the same for `alice` in `home`, `work` in `alice`, and `test.txt` in `work`. Each dentry it finds becomes the directory for the next name.
4. The last name, `test.txt`, gives the dentry and inode that the `struct file` is made for.

#### 1.1.2 A relative path, `.`, `..` and mount points

A path that does not start with `/` starts from the process's current directory (`task_struct->fs->pwd`):

1. cat runs in `/home/alice` and calls `open("work/test.txt")`.
2. The walk starts at the dentry `alice`, not at `/`.
3. It looks up `work` in `alice`, then `test.txt` in `work`, as in steps 2 to 4 above.
   On the way, in any kind of path:

- `.` stays in the same directory.
- `..` moves to the parent, through `d_parent`.
- If a name is a mount point, the walk goes on in the root of the file system mounted there.

<details>
<summary>open(): from a path to a struct file</summary>
- `do_sys_openat2()` ([fs/open.c](https://github.com/torvalds/linux/blob/master/fs/open.c)) → `do_file_open()` ([fs/namei.c](https://github.com/torvalds/linux/blob/master/fs/namei.c); `do_filp_open()` in older kernels) → `path_openat()`.
- `link_path_walk()` looks up each name, first in the dentry cache (`lookup_fast()`, [fs/dcache.c](https://github.com/torvalds/linux/blob/master/fs/dcache.c)), then through the directory's `i_op->lookup`, for xfs `xfs_vn_lookup()` ([fs/xfs/xfs_iops.c](https://github.com/torvalds/linux/blob/master/fs/xfs/xfs_iops.c)). It calls `xfs_lookup()`, which finds the inode number in the directory and gets the inode with `xfs_iget()`, checking the inode cache first.
- `do_dentry_open()` fills in the `struct file`, with `f_op` taken from the inode's `i_fop`, and `fd_install()` ([fs/file.c](https://github.com/torvalds/linux/blob/master/fs/file.c)) puts it in the FD table.
</details>

### 1.2 Why the name (dentry) and the file (inode) are kept apart

- **Hard links are possible.** One inode can have several names: after `ln test.txt test2.txt`, the dentries `test.txt` and `test2.txt` both point to inode 524311. A single name field in the inode could not hold both. The inode counts its names in `i_nlink`: 1 before `ln`, 2 after it, and back to 1 after `rm test2.txt`; `ls -l` shows this count in its second column.
- **Renaming touches only the name.** `mv test.txt done.txt` changes the entry in `work` and the dentry's `d_name`. The inode, its data and every `struct file` that has it open stay as they are: cat keeps reading, and `/proc/PID/fd` now shows `done.txt`.
- **A file can outlive its name.** `rm test.txt` removes the name and makes `i_nlink` 0, but cat still has the inode through `f_inode` and can go on reading. The inode and its data are freed only when the last open is closed.
- **A name can exist without a file.** When a program looks up `/home/alice/work/missing.txt` and it does not exist, the kernel keeps a negative dentry for it, with no inode, so the next lookup of the same missing name needs no disk access. There is no inode to put such a name in.
- **It is how the disk is laid out.** xfs and ext4 store names in directories (`test.txt → 524311` in `work`) and file attributes in inodes, separately. The dentry and the inode are the in-memory copies of those two things.

### 1.3 Which parts depend on the file system

- **`struct file` and `struct dentry`** are the VFS's own; nothing on the disk corresponds to a `struct file`.
- **`struct inode` and `struct super_block`** are filled in by each file system:
  - **xfs, ext4**: read from their own formats on the disk.
  - **vfat**: made up from the directory entry, since FAT has no inodes, owners or permissions.
  - **tmpfs**: kept in RAM only.
  - **proc**: made up when a name such as `/proc/1234` is looked up.
  - **NFS**: filled in from the server's answers.

## 2. Regular files, hard links and symbolic links

![Three cases, each shown as process fd, struct file, dentry, inode and data; every struct file points both to its dentry (f_path) and, in blue, straight to its inode (f_inode). 1: cat's fd[3], a struct file, the dentry test.txt and inode 524311, a regular file with i_nlink 1. 2: after ln test.txt test2.txt, cat opened test.txt and vim opened test2.txt; the two dentries and both struct files point to the same inode 524311, with i_nlink 2. 3: after ln -s test.txt test-link, tail calls open("test-link"): step 1 finds the dentry test-link, step 2 its inode 524500 is a symbolic link whose data is the path test.txt, step 3 the kernel looks up test.txt, and step 4 tail's struct file is made for the dentry test.txt and inode 524311, never for test-link](img/vfs-links.svg)

### 2.1 What open() does with a symbolic link

When `tail` calls `open("test-link")` and `test-link` is a symbolic link:

1. **The name is looked up (no `struct file` yet).** The path is walked as in 1.1, `/` → `home` → `alice` → `work` → `test-link`, with dentries and inodes only.
2. **The inode's type is checked.** The `i_mode` of inode 524500, which the dentry `test-link` points to through `d_inode`, says "symbolic link".
3. **The lookup goes on with the text inside.** The contents of this file are the text `test.txt`. The kernel's lookup code ([fs/namei.c](https://github.com/torvalds/linux/blob/master/fs/namei.c)) reads it, looks up `test.txt` in `work` again, and reaches the dentry `test.txt` and inode 524311.
4. **Only now is the `struct file` made.** It is made for test.txt, the file that was reached: `f_path.dentry` points to the dentry `test.txt`, `f_inode` to inode 524311, and `f_op` to xfs's functions. It is put in tail's `fd[3]`, and `open()` returns 3.
   When a regular file such as `test.txt` is opened, step 1 is followed directly by step 4. Steps 2 and 3 come in between only for a symbolic link.

### 2.2 Which path a symbolic link leads to

Which path step 3 looks up depends on the text in the link:

- **A relative path**, such as `test.txt`, is looked up from the directory that holds the link, `work`, not from the program's current directory. So `test.txt` means `/home/alice/work/test.txt`.
- **An absolute path**, such as `/home/alice/work/test.txt` (made with `ln -s /home/alice/work/test.txt test-link`), starts again from `/` and walks `/`, `home`, `alice`, `work`, `test.txt`.
- **`..` works as usual**: a link in `work` that holds `../notes/a.txt` leads to `/home/alice/notes/a.txt`.
- **Links in the middle of a path are followed too.** If `/home/alice/w` is a link to `work`, opening `/home/alice/w/test.txt` follows `w` to `work` and goes on with `test.txt`.
- **A link may lead to another link.** The kernel follows at most 40 links in one lookup, then fails with `ELOOP` ("Too many levels of symbolic links"). With `O_NOFOLLOW`, `open()` refuses to follow a link in the last name and fails with `ELOOP` instead.
  The size that `ls -l` shows for a link is the length of this text: `test-link -> test.txt` has size 8, the 8 characters of `test.txt`.

## 3. How the VFS calls individual file systems

The VFS reaches a file system only through tables of pointers to functions, such as `struct file_operations`. The file system fills the tables in and puts their addresses in the VFS objects; the VFS calls through them and never calls xfs or ext4 by name.

### 3.1 Registering a file system in the VFS objects

1. **The file system registers itself.** At boot or when its module is loaded, it calls `register_filesystem()` ([fs/filesystems.c](https://github.com/torvalds/linux/blob/master/fs/filesystems.c)) with a `struct file_system_type` that carries its name, such as `xfs`. `mount -t xfs` finds it by that name.
2. **Mounting fills in the superblock.** The file system makes the `struct super_block` and sets `s_op` to its table of superblock functions.
3. **Each inode gets the file system's tables.** When the file system reads an inode into memory, it sets `i_op` (functions on names: look up, create, link, rename) and `i_fop` (functions on the contents: read, write, fsync), chosen by the type of the file.
4. **`open()` copies the table into the file.** The new `struct file` gets `f_op = inode->i_fop` (`do_dentry_open()` in [fs/open.c](https://github.com/torvalds/linux/blob/master/fs/open.c)).
   Device files and sockets get their table elsewhere: opening a device file replaces `f_op` with the device driver's table, and `socket()` makes a `struct file` with the socket code's table, without any path.

### 3.2 Calling a file system from a system call

1. `read(3, buf, n)` enters the kernel, and the VFS takes the `struct file` from `fd[3]`.
2. The VFS checks `f_flags` and calls `file->f_op->read_iter(...)` ([fs/read_write.c](https://github.com/torvalds/linux/blob/master/fs/read_write.c)). This line is the same for every file.
3. For test.txt, `f_op` points to xfs's table, so xfs's read function runs, `xfs_file_read_iter()`. It reads the file's pages through the page cache.
4. `write()` does the same with `f_op->write_iter`.
   What a `read()` reaches depends only on `f_op`: xfs's function for test.txt, the driver's for `/dev/null`, the socket code's for a socket. `s_op`, `i_op`, `d_op` and `a_ops` are called the same way. How each file system does its part is a subject for a page of its own.

## Seeing them

| Command                                                      | What it shows                                                                                                  |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `ls -i`, `stat /home/alice/work/test.txt`                    | The inode number, the link count, the size and the times of a file                                             |
| `df -i`                                                      | How many inodes each file system has and uses; a file system can run out of inodes before it runs out of space |
| `ls -l /proc/<pid>/fd`                                       | A process's fds and the path of each open file                                                                 |
| `cat /proc/<pid>/fdinfo/3`                                   | The offset (`pos`) and flags of the file object behind fd 3                                                    |
| `cat /proc/sys/fs/file-nr`                                   | How many file objects exist in the whole system, and the limit                                                 |
| `cat /proc/sys/fs/dentry-state`, `cat /proc/sys/fs/inode-nr` | How many dentries and inodes are cached, and how many are unused                                               |
| `sudo slabtop`                                               | The memory used by the caches, such as `dentry`, `inode_cache`, `xfs_inode` and `filp` (`struct file`)         |

## Where it is in the source

The headers of the structures are in the table in section 1.
| What | Where |
| --- | --- |
| The operations tables (`struct file_operations` and the others) | [include/linux/fs.h](https://github.com/torvalds/linux/blob/master/include/linux/fs.h) |
| Path lookup, symbolic links | [fs/namei.c](https://github.com/torvalds/linux/blob/master/fs/namei.c) |
| The dentry cache, the inode cache | [fs/dcache.c](https://github.com/torvalds/linux/blob/master/fs/dcache.c), [fs/inode.c](https://github.com/torvalds/linux/blob/master/fs/inode.c) |
| `open()`, `read()` and `write()`, the FD table | [fs/open.c](https://github.com/torvalds/linux/blob/master/fs/open.c), [fs/read_write.c](https://github.com/torvalds/linux/blob/master/fs/read_write.c), [fs/file.c](https://github.com/torvalds/linux/blob/master/fs/file.c) |
| The page cache, writeback, `fsync()` | [mm/filemap.c](https://github.com/torvalds/linux/blob/master/mm/filemap.c), [fs/fs-writeback.c](https://github.com/torvalds/linux/blob/master/fs/fs-writeback.c), [fs/sync.c](https://github.com/torvalds/linux/blob/master/fs/sync.c) |
| Device files, sockets | [fs/char_dev.c](https://github.com/torvalds/linux/blob/master/fs/char_dev.c), [mm/char-mem.c](https://github.com/torvalds/linux/blob/master/mm/char-mem.c), [net/socket.c](https://github.com/torvalds/linux/blob/master/net/socket.c) |
| xfs, ext4, vfat, tmpfs, proc, NFS | [fs/xfs/](https://github.com/torvalds/linux/tree/master/fs/xfs), [fs/ext4/](https://github.com/torvalds/linux/tree/master/fs/ext4), [fs/fat/](https://github.com/torvalds/linux/tree/master/fs/fat), [mm/shmem.c](https://github.com/torvalds/linux/blob/master/mm/shmem.c), [fs/proc/](https://github.com/torvalds/linux/tree/master/fs/proc), [fs/nfs/](https://github.com/torvalds/linux/tree/master/fs/nfs) |

## References

- The Linux kernel, [Overview of the Linux Virtual File System](https://docs.kernel.org/filesystems/vfs.html) and [Pathname lookup](https://docs.kernel.org/filesystems/path-lookup.html)
- Man pages: [open(2)](https://man7.org/linux/man-pages/man2/open.2.html) (open file descriptions), [read(2)](https://man7.org/linux/man-pages/man2/read.2.html), [write(2)](https://man7.org/linux/man-pages/man2/write.2.html), [fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html), [dup(2)](https://man7.org/linux/man-pages/man2/dup.2.html), [link(2)](https://man7.org/linux/man-pages/man2/link.2.html), [inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html), [path_resolution(7)](https://man7.org/linux/man-pages/man7/path_resolution.7.html), [proc_pid_fdinfo(5)](https://man7.org/linux/man-pages/man5/proc_pid_fdinfo.5.html)

---

← [../filesystems.md](../filesystems.md) | [../../README.md](../../README.md)
