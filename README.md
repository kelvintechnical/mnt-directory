# Lab: What Is the `/mnt` Directory?

- **Series:** linux-ops-mastery — Linux Filesystem Hierarchy Standard
- **Subjects covered:** FHS-reserved temporary manual mount point, contrast with `/media` (automount), loopback mounts of disk images, `mount`, `umount`, `findmnt`, `/proc/mounts` vs `/etc/mtab`, building and tearing down an ext4 loop image cleanly, why "temporary" matters for sysadmin discipline
- **Career arcs covered:** RHCSA (every exam involves at least one ad-hoc mount — NFS, ISO, image recovery — all conventionally to `/mnt`), RHCE (Ansible's `community.general.mount` and `ansible.posix.mount` default the target to `/mnt` for transient mounts), SRE (incident response — mounting a snapshot, a forensic image, a recovered LV under `/mnt` to inspect), DevOps (CI/CD pipelines mounting build artifacts as loop devices), AI/MLOps (mounting tarballed dataset images for one-off training runs)
- **Prerequisite:** Basic `ls`, `cd`, `cat`, `sudo`, shell on RHEL 9; comfort with `mkfs.ext4` exists in muscle memory
- **Time Estimate:** 25 to 40 minutes
- **Difficulty arc:** Task 1 inspect · 2–3 inventory + read · 4–5 demonstrate purpose · 6 capstone audit

---

## Objective

Move from "I'll just mount it somewhere" to **the FHS-defined, sysadmin-disciplined use of `/mnt`** as the temporary manual mount point. By the end of this lab you can navigate `/mnt`, articulate why it is reserved for sysadmin work and not for automount, demonstrate a safe loopback mount of a tiny disk image under `/mnt/test`, inspect the mount table three different ways, and clean up so `/mnt` is empty when you finish — exactly as the FHS expects.

The capstone is an RHCSA-realistic prompt: *"Create a 64 MB ext4 disk image, mount it as a loopback under `/mnt/loop`, write a test file to it, verify it appears in `findmnt`, and cleanly unmount and remove the image."*

> **Lab safety note:** Tasks 1–3 are pure inspection. Tasks 4–6 build and tear down a **loopback file** under `/tmp` and a mount under `/mnt/loop`. The image lives in `/tmp` so even if something goes wrong the data is gone on next reboot. Cleanup MUST `umount` first and remove the image file — never just `rm` a mounted file.

---

## Concept: Why `/mnt` Exists

The FHS reserves `/mnt` as the **conventional empty directory where the sysadmin temporarily mounts filesystems** — NFS exports, ISO images, loopback disk images, snapshots, recovered volumes, rescue chroots. It is the **counterpart to `/media`**: `/media` is for automatic, user-session-scoped removable media; `/mnt` is for **deliberate, sysadmin-scripted, transient mounts**.

```
   ┌─────────────────────────────────────────────────────────────┐
   │  Sysadmin needs to inspect / repair / migrate a filesystem  │
   │       │                                                       │
   │       ▼                                                       │
   │  mkdir /mnt/<purpose>     (or use the bare /mnt for one-off)  │
   │       │                                                       │
   │       ▼                                                       │
   │  mount /dev/sdX1 /mnt/<purpose>                              │
   │  mount -o loop /path/to/image.img /mnt/<purpose>             │
   │  mount -t nfs server:/exp /mnt/<purpose>                     │
   │       │                                                       │
   │       ▼                                                       │
   │  Do your work — read, copy, repair, audit.                    │
   │       │                                                       │
   │       ▼                                                       │
   │  umount /mnt/<purpose>                                       │
   │  rmdir  /mnt/<purpose>                                       │
   │       │                                                       │
   │       ▼                                                       │
   │  /mnt is empty again — FHS contract honored.                  │
```

By **convention** (FHS 2.0, 1997), `/mnt` is left **empty** when no temporary mount is in progress. Distributions never populate `/mnt` themselves. A sysadmin who leaves `/mnt/old_disk` permanently mounted with no documentation is doing it wrong: persistent mounts belong under `/srv`, `/var/lib/<app>`, `/data`, etc., with a matching `/etc/fstab` entry — not stashed in `/mnt`.

> **Why this matters:** Every RHCSA-style "mount this NFS / mount this image / look inside this snapshot" task assumes `/mnt`. Putting it elsewhere works but signals inexperience. Conversely, finding random persistent mounts under `/mnt` on a server you inherited is a tell that previous engineers cut corners — those mounts probably belong somewhere else and probably are not in `/etc/fstab`.

---

## 📜 Why `/mnt` Exists — The Story

In the original UNIX tradition there was exactly **one** mount point: the root filesystem `/`. As multi-disk machines became common in the 1980s, sysadmins started picking arbitrary directory names to mount extra filesystems: `/usr`, `/home`, `/opt`, `/data`. These became "well-known" and eventually got into the **FSSTND** (1994) and then the **FHS** (1997).

The FHS authors realized that on top of the well-known persistent mount points, there was a **second category** of mounts: **temporary, sysadmin-driven, throw-away** mounts. Examples: testing a new disk before adding it to fstab, mounting a snapshot for inspection, mounting an ISO to extract a single file, mounting a foreign filesystem to copy data off it. These had no business sitting in `/usr` or `/data` because they were not part of the long-term layout.

So FHS 2.0 (1997) defined `/mnt` as: *"This directory is provided so that the system administrator may temporarily mount a filesystem as needed. The content of this directory is a local issue and should not affect the manner in which any program is run."*

The contract is:

1. **The system never populates `/mnt`.** No package, no service, no installer drops files there.
2. **The sysadmin populates `/mnt` only briefly.** Mount → use → unmount.
3. **Programs do not look in `/mnt`** for anything — paths under `/mnt` are not part of the system layout.

Later, FHS 2.3 (2004) introduced **`/media`** for automatically-mounted **removable media** so that desktop session managers (and, eventually, udisks2) had a separate reserved name and would not clash with the sysadmin's `/mnt` work.

On modern RHEL 9, `/mnt` ships as a bare empty directory mode `0755` owned by `root:root`. It stays that way until a sysadmin uses it.

> **The point of the story:** `/mnt` is the **sysadmin's scratch pad**. The discipline is to use it for transient mounts, document them while they are mounted, and clean up immediately afterward. The empty state is the **goal state**.

---

## 👪 The `/mnt` Family — Who Lives There

### `/mnt` siblings in the FHS hierarchy

| Path | Reserved for | Lifetime | Owner |
|---|---|---|---|
| `/mnt` | Sysadmin **manual** mounts | Transient (minutes to days) | root |
| `/media` | **Automatic** mounts of removable media | Per-session | root (parent), user (subdirs) |
| `/run/media/<user>/` | Modern udisks2 automount path | Per-session | user |
| `/srv` | **Persistent** service data | Permanent | service-specific |
| `/var/lib/<app>` | **Persistent** application state | Permanent | app-specific |

### Common things sysadmins mount under `/mnt`

| What | Example command |
|---|---|
| ISO image | `mount -o loop ./rhel.iso /mnt/iso` |
| Raw disk image | `mount -o loop ./image.img /mnt/loop` |
| Recovered LV from snapshot | `mount /dev/vg/snap /mnt/snap` |
| Remote NFS export | `mount -t nfs nas:/exp /mnt/nfs` |
| Remote SMB share | `mount -t cifs //srv/share /mnt/smb -o credentials=...` |
| External disk for migration | `mount /dev/sdb1 /mnt/old` |
| Rescue chroot environment | `mount --bind /dev /mnt/rescue/dev; chroot /mnt/rescue` |

### Three ways to ask "what is mounted?"

| Tool | What it shows | Format |
|---|---|---|
| `mount` (no args) | Kernel mount table | `<src> on <tgt> type <fs> (<opts>)` |
| `findmnt` | Tree view, structured | Indented tree |
| `cat /proc/mounts` | Kernel's raw view | One line per mount, space-separated |
| `cat /proc/self/mountinfo` | Most detailed (mount IDs, propagation) | Long lines |
| `cat /etc/mtab` | Legacy — symlink to `/proc/mounts` on RHEL 9 | Same as `/proc/mounts` |

> **The point of the family tree:** `mount` and `findmnt` are friendly wrappers. `/proc/mounts` is the source of truth. `/etc/mtab` is a backward-compat symlink. Use `findmnt` for everyday work; use `/proc/mounts` when scripting.

---

## 🔬 The Anatomy of `mount -o loop image.img /mnt/loop` — In One Diagram

```
$ sudo mount -o loop /tmp/test.img /mnt/loop
       │           │       │            │
       │           │       │            └─ Mount point (existing empty directory)
       │           │       └─ Source: an ordinary FILE, not a block device
       │           └─ Option: use a loop device to expose the file as a block device
       └─ The mount command (needs root or appropriate capability)

What the kernel actually does on `mount -o loop`:
  1. The mount(8) command opens /tmp/test.img.
  2. It asks the kernel for a free /dev/loop<N> device (or one is auto-allocated).
  3. The kernel binds /dev/loop<N> to the open file: any I/O to /dev/loop<N>
     becomes I/O to the file at the corresponding offset.
  4. mount(8) calls mount(2) with source=/dev/loop<N>, target=/mnt/loop.
  5. The kernel runs the filesystem driver (ext4 here), reads the superblock,
     and attaches the filesystem to /mnt/loop in the VFS tree.
  6. ls /mnt/loop now shows the contents of the filesystem inside the image.

What `umount` does:
  1. umount(8) calls umount(2) on /mnt/loop.
  2. Kernel detaches the filesystem from the VFS tree.
  3. With -d on `losetup` (or modern util-linux's default behavior), the loop
     device is freed.
  4. Now you can safely `rm /tmp/test.img`.
```

> **Reading rule:** A loopback mount turns a **file** into a **block device**. The loop driver mediates. Once mounted, the kernel does not know or care that the backing store is a file — to all upstream code, it is just another block device.

---

## 📚 `/mnt` Reference Table

| Goal | Command | Notes |
|---|---|---|
| Confirm `/mnt` is empty | `ls -la /mnt` | Just `.` and `..` on a clean system |
| Create a sub-mountpoint | `sudo mkdir /mnt/<purpose>` | Convention: descriptive name |
| Mount a block device | `sudo mount /dev/sdX1 /mnt/<purpose>` | Default fstype = auto-detect |
| Mount an ISO loopback | `sudo mount -o loop file.iso /mnt/iso` | Read-only by default |
| Mount a raw image loopback | `sudo mount -o loop file.img /mnt/loop` | Read-write |
| Mount NFS export | `sudo mount -t nfs srv:/exp /mnt/nfs` | Requires `nfs-utils` |
| Mount SMB / CIFS share | `sudo mount -t cifs //srv/sh /mnt/smb -o credentials=...` | Requires `cifs-utils` |
| Show mount table (tree) | `findmnt` | Best everyday view |
| Show mount table (flat) | `mount` or `cat /proc/mounts` | Scripting-friendly |
| Find a specific mount | `findmnt /mnt/loop` | Show one mountpoint |
| Force unmount | `sudo umount -f /mnt/<purpose>` | Last resort |
| Lazy unmount | `sudo umount -l /mnt/<purpose>` | Detach when refs drop |
| Free a loop device | `sudo losetup -d /dev/loop0` | Usually auto-freed |

> **Rule one of `/mnt`:** Mount, work, unmount, remove the subdirectory. Leave `/mnt` empty when you walk away.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | EX200 includes NFS-mount and bind-mount tasks. The expected destination is always `/mnt/<purpose>`. |
| **RHCE candidate** | Ansible's `mount` modules accept any path, but well-written roles target `/mnt` for transient operations and `/srv` or `/var/lib/<app>` for persistent ones. |
| **SRE / Platform** | Recovering from a corrupted root: boot rescue → mount the busted root under `/mnt/sysroot` → chroot → repair. Standard procedure. |
| **DevOps** | CI runner steps that pull artifact tarballs sometimes mount them via loopback to inspect contents; `/mnt/build-N` is a fine convention. |
| **AI / MLOps** | Datasets shipped as squashfs or ext4 images are loop-mounted under `/mnt/dataset` for read-only training; the model never knows it's a loop device. |

---

## 🔧 The 6 Tasks

> Six phases that build the **inspect → understand → mount → verify → cleanup** loop, ending with a real loopback mount you create and tear down cleanly.

---

### Task 1 — Inspect `/mnt` and confirm it is empty

**Purpose:** Verify that `/mnt` exists, is owned by root, is mode `0755`, and is empty — the expected FHS-conformant state.

```bash
ls -la /mnt
stat -c '%n  mode=%A  owner=%U:%G  size=%s bytes' /mnt
findmnt /mnt 2>/dev/null || echo "(/mnt is NOT itself a mount point — expected)"
echo "==> /mnt is currently $( [ -z "$(ls -A /mnt)" ] && echo EMPTY || echo NON-EMPTY )"
```

**Human-Readable Breakdown:** List `/mnt` with hidden files, print mode and owner explicitly, ask `findmnt` whether `/mnt` itself is a mount point (it should not be), and conclude with an explicit EMPTY / NON-EMPTY verdict.

**Reading it left to right:** `ls -la` shows just `.` and `..` on a clean system. `stat -c` formats the metadata. `findmnt /mnt` returns nothing because `/mnt` is just a directory on `/`. The shell check `[ -z "$(ls -A /mnt)" ]` is true iff `/mnt` has no entries.

**The story:** The empty state is **success**. This is the directory you maintain at zero entries except when actively using it. Inheriting a box where `/mnt/oldserver` has been mounted for two years is a warning sign.

**Expected output:**

```text
total 0
drwxr-xr-x.  2 root root   6 May 26 12:00 .
dr-xr-xr-x. 18 root root 244 May 26 12:00 ..
/mnt  mode=drwxr-xr-x  owner=root:root  size=6 bytes
(/mnt is NOT itself a mount point — expected)
==> /mnt is currently EMPTY
```

**Switches**

| Token | Meaning |
|---|---|
| `ls -la` | Long listing, all entries |
| `ls -A` | All entries except `.` and `..` |
| `stat -c FORMAT` | Print custom stat fields |
| `findmnt PATH` | Empty if PATH is not itself a mount |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/mnt` missing | `mkdir /mnt` to recreate (very unusual on RHEL 9) |
| Entries inside `/mnt` | Inherited from previous engineer — audit `findmnt -R /mnt` first |
| `/mnt` shows as a mount point | Someone bind-mounted onto it — `findmnt /mnt` to see source |

---

### Task 2 — Articulate why FHS reserves `/mnt` for sysadmin

**Purpose:** Compare `/mnt` and `/media` to ensure you can explain the difference in an interview.

```bash
ls -ld /mnt /media
echo
echo "FHS distinguishes /mnt and /media as follows:"
echo "  /mnt    = SYSADMIN, MANUAL, TEMPORARY mounts (NFS test, ISO inspect, ...)."
echo "  /media  = AUTOMOUNT parent for REMOVABLE MEDIA (USB, SD, optical)."
echo
echo "On modern RHEL 9, automount actually lands at /run/media/<user>/<label>."
echo "But /media is still RESERVED — distros never populate it."
echo
echo "What lives under each on this host RIGHT NOW:"
echo "  /mnt:    $(ls -A /mnt   2>/dev/null | tr '\n' ' ')"
echo "  /media:  $(ls -A /media 2>/dev/null | tr '\n' ' ')"
```

**Human-Readable Breakdown:** Show the modes and owners of both directories (typically identical), then print a plain-English statement of the FHS distinction, and snapshot the current contents of each.

**Reading it left to right:** The directories look identical on disk. The difference is **policy and convention**: `/mnt` for you, `/media` for the desktop automounter. Mixing them works technically but signals you do not know the convention.

**The story:** Two empty `root:root` directories with the same mode but different audiences. The discipline is to use `/mnt` and leave `/media` alone.

**Expected output:**

```text
drwxr-xr-x. 2 root root 6 May 26 12:00 /media
drwxr-xr-x. 2 root root 6 May 26 12:00 /mnt

FHS distinguishes /mnt and /media as follows:
  /mnt    = SYSADMIN, MANUAL, TEMPORARY mounts (NFS test, ISO inspect, ...).
  /media  = AUTOMOUNT parent for REMOVABLE MEDIA (USB, SD, optical).

On modern RHEL 9, automount actually lands at /run/media/<user>/<label>.
But /media is still RESERVED — distros never populate it.

What lives under each on this host RIGHT NOW:
  /mnt:
  /media:
```

**Switches**

| Token | Meaning |
|---|---|
| `ls -ld DIR` | Directory entry, not contents |
| `ls -A` | Skip `.` and `..` |
| `tr '\n' ' '` | Flatten output to one line for clean printf |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/media` is empty but `/mnt` is full | Your work-in-progress mounts are still there — clean up after Task 6 |
| `/media` is non-empty | Investigate before deleting — see the media-directory lab |

---

### Task 3 — Survey the current mount table three ways

**Purpose:** Use `mount`, `findmnt`, and `/proc/mounts` to confirm there are no current mounts under `/mnt`, and understand how the three views differ.

```bash
echo "==> findmnt (structured tree view):"
findmnt -R / | head -20
echo
echo "==> Anything under /mnt? (findmnt -R /mnt)"
findmnt -R /mnt 2>/dev/null || echo "(no mounts under /mnt)"
echo
echo "==> mount (legacy view, one line per mount):"
mount | grep -E '^(/dev|tmpfs|nfs|loop)' | head -10
echo
echo "==> /proc/mounts (kernel raw view):"
head -5 /proc/mounts
echo
echo "==> /etc/mtab is a symlink on RHEL 9:"
ls -l /etc/mtab
```

**Human-Readable Breakdown:** Show the top of the mount tree via `findmnt`, narrow to `/mnt` (should show nothing yet), show the same data via the legacy `mount` command, peek at `/proc/mounts` (kernel's view), and prove that `/etc/mtab` is just a symlink into `/proc` on RHEL 9.

**Reading it left to right:** `findmnt -R /` walks the tree from the root, showing every nested mount. `findmnt -R /mnt` returns nothing because nothing is mounted there yet. `mount` is the old POSIX-ish text format. `/proc/mounts` is what the kernel currently has loaded — the authoritative view. `/etc/mtab` is preserved as a symlink for ancient tooling that still reads it.

**The story:** Pick **one** view and use it consistently. Most engineers settle on `findmnt` for interactive work, `/proc/mounts` for scripts. They tell the same story; the tools just dress it differently.

**Expected output:**

```text
==> findmnt (structured tree view):
TARGET                                  SOURCE                                FSTYPE     OPTIONS
/                                       /dev/mapper/rhel-root                 xfs        rw,relatime
├─/proc                                 proc                                  proc       rw,nosuid,nodev,noexec
│ └─/proc/sys/fs/binfmt_misc            systemd-1                             autofs     rw,relatime
├─/sys                                  sysfs                                 sysfs      rw,nosuid,nodev,noexec
│ ├─/sys/kernel/security                securityfs                            securityfs rw,nosuid,nodev,noexec
...

==> Anything under /mnt? (findmnt -R /mnt)
(no mounts under /mnt)

==> mount (legacy view, one line per mount):
/dev/mapper/rhel-root on / type xfs (rw,relatime,seclabel,attr2,inode64,logbufs=8)
tmpfs on /dev/shm type tmpfs (rw,nosuid,nodev,seclabel)
tmpfs on /run type tmpfs (rw,nosuid,nodev,seclabel,size=801684k,nr_inodes=819200,mode=755)

==> /proc/mounts (kernel raw view):
/dev/mapper/rhel-root / xfs rw,seclabel,relatime,attr2,inode64,logbufs=8,logbsize=32k,noquota 0 0
proc /proc proc rw,nosuid,nodev,noexec,relatime 0 0
sysfs /sys sysfs rw,nosuid,nodev,noexec,relatime,seclabel 0 0
tmpfs /dev/shm tmpfs rw,nosuid,nodev,seclabel,inode64 0 0
devpts /dev/pts devpts rw,nosuid,noexec,relatime,seclabel,gid=5,mode=620,ptmxmode=000 0 0

==> /etc/mtab is a symlink on RHEL 9:
lrwxrwxrwx. 1 root root 17 Sep  9  2025 /etc/mtab -> ../proc/self/mounts
```

**Switches**

| Token | Meaning |
|---|---|
| `findmnt -R PATH` | Recursive tree from PATH |
| `mount` (no args) | Legacy mount table |
| `/proc/mounts` | Kernel raw view |
| `/etc/mtab` | Symlink to `/proc/self/mounts` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `findmnt` not found | `dnf install util-linux` (should be present on RHEL 9) |
| `/etc/mtab` is a regular file | Old install — usually still works, but expect it to drift from kernel state |
| `/proc/mounts` empty | proc is not mounted — bigger problem than this lab can solve |

---

### Task 4 — Build a tiny ext4 image and prepare `/mnt/loop`

**Purpose:** Create a 64 MB sparse file, lay an ext4 filesystem on it, and prepare an empty mount point `/mnt/loop` to mount it under.

```bash
sudo -i
mkdir -p /mnt/loop
truncate -s 64M /tmp/lab-loop.img
ls -lh /tmp/lab-loop.img
file /tmp/lab-loop.img

mkfs.ext4 -L LABLOOP /tmp/lab-loop.img
file /tmp/lab-loop.img
ls -ld /mnt/loop
```

**Human-Readable Breakdown:** Become root, ensure `/mnt/loop` exists, create a sparse 64 MB file under `/tmp` with `truncate`, confirm it is "data" with `file`, format it as ext4 with the label `LABLOOP`, and confirm `file` now reports it as "Linux rev 1.0 ext4 filesystem data".

**Reading it left to right:** `truncate -s 64M` creates a file appearing to be 64 MB without writing any data (sparse). `mkfs.ext4` writes ext4 superblock and metadata to the file as if it were a block device — the loop layer is **not** involved yet; `mkfs.ext4` just reads/writes the file directly. The mount in Task 5 is where loop comes in.

**The story:** You have just built, in two commands, a self-contained ext4 disk image. This is the exact technique used to build cloud images, container layers, and test scaffolding. Every CI pipeline that creates a "fake disk" does these two steps.

**Expected output:**

```text
-rw-r--r--. 1 root root 64M May 26 12:05 /tmp/lab-loop.img
/tmp/lab-loop.img: data
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done
Creating filesystem with 65536 1k blocks and 16384 inodes
Filesystem UUID: 8b6f3d1e-...-...-b1a2c3d4e5f6
Superblock backups stored on blocks:
        8193, 24577, 40961, 57345

Allocating group tables: done
Writing inode tables: done
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done

/tmp/lab-loop.img: Linux rev 1.0 ext4 filesystem data, UUID=8b6f3d1e-... (extents) (64bit) (large files) (huge files)
drwxr-xr-x. 2 root root 6 May 26 12:05 /mnt/loop
```

**Switches**

| Token | Meaning |
|---|---|
| `truncate -s SIZE FILE` | Create / resize FILE to SIZE bytes (sparse) |
| `mkfs.ext4 -L LABEL FILE` | Format FILE as ext4 with LABEL |
| `file FILE` | Identify a file's content type |
| `mkdir -p` | Create dir, no error if it exists |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `mkfs.ext4: command not found` | `dnf install e2fsprogs` |
| `Permission denied` writing to `/tmp` | Use `/var/tmp` instead, or run as root |
| `truncate: command not found` | `dnf install coreutils` (highly unusual to be missing) |

---

### Task 5 — Loopback-mount the image and inspect the mount table

**Purpose:** Mount the image as a loopback device under `/mnt/loop`, write a file inside, and verify everything via `findmnt` and `losetup`.

```bash
mount -o loop /tmp/lab-loop.img /mnt/loop
findmnt /mnt/loop
mount | grep /mnt/loop
losetup -a | grep lab-loop.img

ls -ld /mnt/loop
df -h /mnt/loop

echo "hello from the loopback image" > /mnt/loop/hello.txt
ls -l /mnt/loop
cat /mnt/loop/hello.txt
```

**Human-Readable Breakdown:** Mount the image with `-o loop`, confirm it appears in the mount table three ways (`findmnt`, `mount`, `losetup`), check the disk usage, drop a small text file inside, and read it back.

**Reading it left to right:** `mount -o loop` tells `mount(8)` to allocate a `/dev/loopN` device backing the file. `findmnt /mnt/loop` shows the mount with its `loopN` source. `losetup -a` lists loop devices and the files they back. `df -h /mnt/loop` shows the 64 MB filesystem. Writing and reading `hello.txt` proves the mount is read-write.

**The story:** A file just became a filesystem. Anything the kernel can do with a regular block device, it can now do with this file. This is how container layer images work, how Docker's overlay layers work, how cloud VMs boot from disk images.

**Expected output:**

```text
TARGET    SOURCE      FSTYPE OPTIONS
/mnt/loop /dev/loop0  ext4   rw,relatime,seclabel
/dev/loop0 on /mnt/loop type ext4 (rw,relatime,seclabel)
/dev/loop0: [0035]:1234567 (/tmp/lab-loop.img)
drwxr-xr-x. 3 root root 1024 May 26 12:06 /mnt/loop
Filesystem      Size  Used Avail Use% Mounted on
/dev/loop0       58M  264K   53M   1% /mnt/loop
total 1
-rw-r--r--. 1 root root 30 May 26 12:06 hello.txt
hello from the loopback image
```

**Switches**

| Token | Meaning |
|---|---|
| `mount -o loop FILE TARGET` | Loop-mount a file as a filesystem |
| `losetup -a` | List all current loop bindings |
| `df -h` | Disk usage of the mounted filesystem |
| `/dev/loopN` | Kernel-allocated loop device |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `mount: failed to setup loop device` | All loop devices in use — `losetup -D` to clear unused ones |
| `wrong fs type, bad option` | Forgot `-o loop` for a file source |
| `Permission denied` writing inside `/mnt/loop` | Mount was somehow read-only — check `findmnt` `OPTIONS` |
| `findmnt` does not show loop device | Mount silently failed — re-run with verbose `mount -v -o loop ...` |

---

### Task 6 — Capstone: clean unmount, image deletion, and `/mnt` returned to empty

**Task statement:** *"Unmount `/mnt/loop` cleanly. Confirm no loop device is still bound to the image. Remove the image file. Remove the `/mnt/loop` directory. Verify `/mnt` is empty again."*

**Purpose:** Practice the discipline that defines correct `/mnt` use: the cleanup is as important as the mount itself.

```bash
echo "=== Before cleanup ==="
findmnt /mnt/loop
losetup -a | grep lab-loop.img || echo "(no loop device bound)"
ls -ld /mnt/loop /tmp/lab-loop.img

echo
echo "=== Cleanup sequence ==="
umount /mnt/loop
echo "after umount:"
findmnt /mnt/loop 2>/dev/null || echo "  /mnt/loop no longer mounted"
losetup -a | grep lab-loop.img || echo "  loop device released"

rmdir /mnt/loop
echo "after rmdir /mnt/loop:"
ls -ld /mnt/loop 2>/dev/null || echo "  /mnt/loop removed"

rm -f /tmp/lab-loop.img
echo "after rm of image:"
ls -l /tmp/lab-loop.img 2>/dev/null || echo "  /tmp/lab-loop.img removed"

echo
echo "=== Final state of /mnt ==="
ls -la /mnt
echo "==> /mnt is $( [ -z "$(ls -A /mnt)" ] && echo EMPTY || echo NON-EMPTY )"
```

**Human-Readable Breakdown:** Snapshot the "before" state (mount visible, loop device bound, mountpoint and image both present), then run the four cleanup steps in order — `umount`, `rmdir`, `rm` — and verify after each. End with a final `ls -la /mnt` to prove the directory is empty again.

**Layer stack you tore down:**

```text
hello.txt (inside ext4)
  └── ext4 filesystem (inside /tmp/lab-loop.img)
        └── /dev/loop0 (kernel loop driver)
              └── mount(2) at /mnt/loop
                    └── /mnt/loop directory (created in Task 4)
                          └── /mnt (FHS-reserved, empty in steady state)

`umount`         tears down the mount(2) and releases the loop binding.
`rmdir /mnt/loop` removes the temporary subdirectory.
`rm` of image    reclaims disk space.
```

**The story:** This is the **full discipline cycle**. You created a temporary mount, did the work, and left `/mnt` exactly the way you found it. This is the habit that distinguishes a senior sysadmin from an intermediate one — the cleanup is non-optional, and verifying the cleanup is automatic.

**Expected verification output:**

```text
=== Before cleanup ===
TARGET    SOURCE      FSTYPE OPTIONS
/mnt/loop /dev/loop0  ext4   rw,relatime,seclabel
/dev/loop0: [0035]:1234567 (/tmp/lab-loop.img)
drwxr-xr-x. 3 root root 1024 May 26 12:06 /mnt/loop
-rw-r--r--. 1 root root  64M May 26 12:05 /tmp/lab-loop.img

=== Cleanup sequence ===
after umount:
  /mnt/loop no longer mounted
  loop device released
after rmdir /mnt/loop:
  /mnt/loop removed
after rm of image:
  /tmp/lab-loop.img removed

=== Final state of /mnt ===
total 0
drwxr-xr-x.  2 root root   6 May 26 12:07 .
dr-xr-xr-x. 18 root root 244 May 26 12:00 ..
==> /mnt is EMPTY
```

**Cleanup**

```bash
# Cleanup is part of the capstone itself — verify nothing remains:
findmnt /mnt 2>/dev/null || echo "/mnt is clean"
losetup -a   2>/dev/null | grep -c lab-loop && echo "STRAY LOOP - investigate" || echo "no stray loop devices"
exit
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `umount: target is busy` | A process has a file open under `/mnt/loop` — `lsof /mnt/loop` or `fuser -m /mnt/loop`, then close |
| `rmdir: failed: Directory not empty` | Mount was still there — re-run `umount` first |
| `losetup -a` still shows the loop after umount | Older util-linux — `losetup -d /dev/loop0` explicitly |
| `rm` of a still-mounted image | The mount is now broken — `umount`, then `rm` again |
| `/mnt` still has entries | Leftovers from earlier work — clean manually with `findmnt -R /mnt` to audit |

---

## 🔍 `/mnt` Decision Guide

```
Need to mount something temporarily?
  │
  ├── "Manual, sysadmin-driven, transient"
  │       └── ✅ /mnt/<purpose>   (mount → use → unmount → rmdir)
  │
  ├── "Removable media on a desktop"
  │       └── ✅ Let udisks2 mount at /run/media/<user>/<label>/
  │
  ├── "Persistent service data"
  │       └── ✅ /srv or /var/lib/<app>  (with /etc/fstab entry)
  │
  ├── "Loop-mount a disk image for inspection"
  │       └── ✅ mount -o loop image.img /mnt/loop
  │
  ├── "Mount an NFS export for ad-hoc test"
  │       └── ✅ mount -t nfs srv:/exp /mnt/nfs    (use /srv/<name> for permanent)
  │
  └── "Rescue chroot during boot repair"
          └── ✅ /mnt/sysroot  with bind mounts of /dev, /proc, /sys
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Inspected `/mnt` and confirmed it is empty mode `0755`
- [ ] 02 Articulated the FHS distinction between `/mnt` (manual) and `/media` (auto)
- [ ] 03 Surveyed the mount table via `findmnt`, `mount`, and `/proc/mounts`
- [ ] 04 Built a 64 MB ext4 disk image with `truncate` and `mkfs.ext4`
- [ ] 05 Loopback-mounted the image under `/mnt/loop` and wrote a test file
- [ ] 06 Cleanly unmounted, removed the directory, removed the image, verified `/mnt` is empty

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Leaving a mount in `/mnt` for weeks | Inherited mess for the next sysadmin | Document with `/etc/fstab` or move under `/srv` |
| `rm` of an image file before `umount` | Mount broken, file still busy | Always `umount` first |
| Forgetting `-o loop` for file sources | `wrong fs type, bad option` | Always `-o loop` when source is a file |
| Mounting under `/media` manually | Confuses automount tooling | Use `/mnt` for manual work |
| Missing `rmdir` after cleanup | `/mnt` accumulates empty subdirs | Always `rmdir` the temporary mountpoint |
| Force-unmount (`-f`) by reflex | Filesystem corruption risk | Find the holder with `lsof` / `fuser` first |
| Using `/etc/mtab` directly in scripts | Stale data on rare distros | Read `/proc/mounts` or use `findmnt --json` |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- "Mount this NFS export and verify it." — the answer ends with `mount -t nfs ...  /mnt/<name>` and a `findmnt` check. Make the path under `/mnt` short and descriptive.

**RHCE candidate**
- Ansible `community.general.mount` with `state: mounted` writes `/etc/fstab` AND mounts now. Use `state: ephemeral` semantics when you do not want persistence — target `/mnt`.

**SRE / Platform interview**
- Rescue scenario: rescue boot → `mount /dev/mapper/rhel-root /mnt/sysroot` → bind `/dev /proc /sys` → `chroot /mnt/sysroot /bin/bash` → repair. Walk through this without hesitating.

**DevOps**
- Image-builder pipelines (kiwi, mkosi, debootstrap): all loop-mount partial filesystems under `/mnt/<job>` during the build.

**AI / MLOps**
- Training datasets shipped as squashfs: `mount -o ro,loop dataset.squashfs /mnt/dataset` and point your data loader there. No copy needed.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| [bin-directory](https://github.com/kelvintechnical/bin-directory) | Where `mount`, `umount`, `findmnt` live |
| [sbin-directory](https://github.com/kelvintechnical/sbin-directory) | Where `mkfs.ext4`, `losetup`, `fsck` live |
| [lib-directory](https://github.com/kelvintechnical/lib-directory) | Filesystem helper libraries |
| [lib64-directory](https://github.com/kelvintechnical/lib64-directory) | 64-bit shared libraries on RHEL 9 |
| [usr-directory](https://github.com/kelvintechnical/usr-directory) | Most mount tooling lives under `/usr/sbin` |
| [etc-directory](https://github.com/kelvintechnical/etc-directory) | `/etc/fstab` for **persistent** mounts (opposite of `/mnt`) |
| [boot-directory](https://github.com/kelvintechnical/boot-directory) | Bootloader sometimes inspects rescue mounts under `/mnt/sysroot` |
| [home-directory](https://github.com/kelvintechnical/home-directory) | User homes — separate from sysadmin scratch |
| [root-directory](https://github.com/kelvintechnical/root-directory) | Root home — where rescue chroots are launched from |
| [var-directory](https://github.com/kelvintechnical/var-directory) | Persistent application state |
| [tmp-directory](https://github.com/kelvintechnical/tmp-directory) | Where loop image files often live during a lab |
| [opt-directory](https://github.com/kelvintechnical/opt-directory) | Third-party software — sometimes installed via loop-mounted ISOs |
| [srv-directory](https://github.com/kelvintechnical/srv-directory) | Persistent service data — long-lived complement to `/mnt` |
| [dev-directory](https://github.com/kelvintechnical/dev-directory) | `/dev/loopN` lives here |
| [proc-directory](https://github.com/kelvintechnical/proc-directory) | `/proc/mounts` source of truth for the mount table |
| [sys-directory](https://github.com/kelvintechnical/sys-directory) | Kernel object tree backing block devices |
| [run-directory](https://github.com/kelvintechnical/run-directory) | tmpfs runtime state (`/run/media/<user>/` lives here) |
| [media-directory](https://github.com/kelvintechnical/media-directory) | Sibling FHS-reserved automount parent |
| [afs-directory](https://github.com/kelvintechnical/afs-directory) | Legacy AFS mount point reserved by FHS |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
