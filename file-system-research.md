# File System Research for Media Storage

Research on the best file system for storing large media collections (movies, TV shows, audiobooks) on external drives.

## Use Case

- 5TB Western Digital Elements external drive
- macOS as primary system
- Streaming via Plex/Jellyfin to Apple TV
- Direct playback on PS5
- Potential Windows compatibility

## File System Comparison

| File System | macOS | Windows | PS5 | Journaling | Notes |
|-------------|-------|---------|-----|------------|-------|
| **exFAT** | Read/Write | Read/Write | Yes | No | Best cross-platform compatibility |
| **NTFS** | Read only | Read/Write | No | Yes | Requires third-party driver for Mac write |
| **APFS** | Read/Write | No | No | Yes | macOS only |
| **HFS+** | Read/Write | No | No | Yes | Legacy Mac format |

## Recommendation: exFAT

For cross-platform media storage, **exFAT** is the best choice because:

- Native read/write on macOS and Windows
- Supported by PS5 for direct USB playback
- No practical file size limit (supports files up to 16 EB)
- Works with Plex/Jellyfin media servers

### Caveat: No Journaling

exFAT lacks journaling, which means:

- More susceptible to corruption if the drive is disconnected improperly
- No automatic recovery from interrupted writes
- **Always eject the drive properly before unplugging**

Some datahoarders prefer NTFS for this reason, using third-party Mac drivers (Paragon NTFS, Tuxera) for write support.

## Media Server Streaming

For streaming setups (Plex, Jellyfin, Infuse):

- The file system only needs to work with the server machine (the Mac)
- TVs and streaming devices receive video over the network — they don't directly access the drive
- Apple TV has no USB port; it requires a media server or NAS

## Serious Data Hoarding Setups

For large collections (tens of terabytes, multiple drives), the r/datahoarder community recommends:

| Solution | Pros | Cons |
|----------|------|------|
| **unRAID** | Easy setup, mixed drive sizes, parity protection | Paid license, slower writes |
| **ZFS (TrueNAS)** | Checksums detect bit-rot, snapshots, enterprise-grade | Complex, requires matched drives, RAM-hungry |
| **MergerFS + SnapRAID** | Flexible, individual drives readable if one fails, good for media | Linux only, manual parity sync |

### MergerFS + SnapRAID

Popular for media servers because:

- Drives spin up individually (not the whole array)
- Can pull a single drive and read it on another system
- Well-suited for "write once, read many" workloads like media libraries

Reference: [Perfect Media Server Guide](https://perfectmediaserver.com/01-overview/faq/)

## Sources

- [Notes on exFAT and Reliability](https://pawitp.medium.com/notes-on-exfat-and-reliability-d2f194d394c2)
- [APFS or HFS or NTFS or exFAT on my external drive](https://darkghosthunter.medium.com/apfs-or-hfs-or-ntfs-or-exfat-on-my-external-drive-595d98d30e3c)
- [Perfect Media Server - FAQs](https://perfectmediaserver.com/01-overview/faq/)
- [Perfect Media Server - SnapRAID](https://perfectmediaserver.com/02-tech-stack/snapraid/)
- [Unraid File Systems Documentation](https://docs.unraid.net/unraid-os/using-unraid-to/manage-storage/file-systems/)
