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

## Sharing the media drive over NFS

### Lines added to /etc/exports

    /srv/nfs/media-kubecraft  10.0.0.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)
    /srv/nfs/media-brasil     10.0.0.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)

### Turn on the NFS server

    sudo systemctl enable --now nfs-server
    sudo exportfs -ra

### Firewall

    sudo firewall-cmd --permanent --add-service=nfs --add-service=rpc-bind --add-service=mountd
    sudo firewall-cmd --reload

### Test from craventhegreat

    showmount -e 10.0.0.195
    sudo mkdir -p /mnt/nfstest
    sudo mount -t nfs 10.0.0.195:/srv/nfs/media-brasil /mnt/nfstest
    touch /mnt/nfstest/hello && ls -l /mnt/nfstest
    rm /mnt/nfstest/hello && sudo umount /mnt/nfstest

    ## Connecting the media shares on my Mac

### Line in /etc/nfs.conf (Mac)

    nfs.client.mount.options = resvport

### Lines in the Mac's fstab (sudo EDITOR=nvim vifs)

    10.0.0.195:/srv/nfs/media-kubecraft /Users/cravencraven/nfstest nfs resvport,rw 0 0
    10.0.0.195:/srv/nfs/media-brasil /Users/cravencraven/nfs-brasil nfs resvport,rw 0 0

### Turn it on

    sudo automount -cv
    ls ~/nfstest ~/nfs-brasil

## Tupac (Fedora) NFS mounts

10.0.0.195:/srv/nfs/media-kubecraft /mnt/media-kubecraft nfs defaults,nofail,_netdev,x-systemd.automount 0 0
10.0.0.195:/srv/nfs/media-brasil /mnt/media-brasil nfs defaults,nofail,_netdev,x-systemd.automount 0 0
