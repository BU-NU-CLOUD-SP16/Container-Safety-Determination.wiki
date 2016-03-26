## Installation
`bash$ sudo apt-get install clamav`

## Updating the database
`bash$ sudo freshclam`

## Scanning the files/directories using ClamAV
    bash$ clamscan OPTIONS File/Folder
    
    Example:
    bash$ clamscan -r temp-dir/
    
    Some results:
    bash$ clamscan -r malicious-files
    ...
    malicious-files/netstat: Unix.Trojan.Agent-37008 FOUND
    malicious-files/ss: Unix.Trojan.Agent-37008 FOUND
    malicious-files/bsd-port/getty: Unix.Trojan.Agent-37008 FOUND
    malicious-files/lsof: Unix.Trojan.Agent-37008 FOUND
    malicious-files/ps: Unix.Trojan.Agent-37008 FOUND
    ...
    ----------- SCAN SUMMARY -----------
    Known viruses: 4297355
    Engine version: 0.98.7
    Scanned directories: 9
    Scanned files: 78
    Infected files: 5
    Data scanned: 6.14 MB
    Data read: 6.31 MB (ratio 0.97:1)
    Time: 8.429 sec (0 m 8 s)
    bash$

## Some important flags

    -r : Scan recursively
    -i : Display only infected files
    
## Github repo for all manuals of ClamAV
https://github.com/vrtadmin/clamav-faq