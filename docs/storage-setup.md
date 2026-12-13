# Storage setup on dell-node

## Media drive (5TB LaCie, /dev/sdb)

Split into two halves: one for KubeCraft, one for Brasil.

### Tools installed

```bash
sudo dnf install -y nfs-utils rsync neovim
```

### Erase the drive

```bash
sudo umount /dev/sdb?*
sudo wipefs -a /dev/sdb
sudo parted /dev/sdb --script mklabel gpt
```

### Split it in two

```bash
sudo parted /dev/sdb --script mkpart media-kubecraft ext4 0% 50%
sudo parted /dev/sdb --script mkpart media-brasil ext4 50% 100%
```

### Format each half

```bash
sudo mkfs.ext4 -m 0 -L media-kubecraft /dev/sdb1
sudo mkfs.ext4 -m 0 -L media-brasil /dev/sdb2
```

### Mount folders (locked so nothing lands on the node's disk if the drive drops)

```bash
sudo mkdir -p /srv/nfs/media-kubecraft /srv/nfs/media-brasil
sudo chattr +i /srv/nfs/media-kubecraft /srv/nfs/media-brasil
```

### Lines added to /etc/fstab

```
LABEL=media-kubecraft  /srv/nfs/media-kubecraft  ext4  defaults,nofail  0  2
LABEL=media-brasil     /srv/nfs/media-brasil     ext4  defaults,nofail  0  2
```

### Attach and check

```bash
sudo systemctl daemon-reload
sudo mount -a
df -h | grep nfs
```

### Media folders

```bash
sudo mkdir -p /srv/nfs/media-kubecraft/movies /srv/nfs/media-kubecraft/shows /srv/nfs/media-kubecraft/audiobooks /srv/nfs/media-kubecraft/music
sudo mkdir -p /srv/nfs/media-brasil/movies /srv/nfs/media-brasil/shows /srv/nfs/media-brasil/audiobooks /srv/nfs/media-brasil/music
sudo chown -R 1000:1000 /srv/nfs/media-kubecraft /srv/nfs/media-brasil
```
