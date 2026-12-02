# Dirty transfers tools
Vibe coded tools to cope with unreliable file transfers.

## Typical use case:
- very large and long file transfers over FTP without printing error
- sha1sum check fails
- download the file multiple time still does not pass checksum
- downloaded file size is correct, errors are juste some random bit flips within the files

## Fileprobe
Fileprobe prints chunks from a large file.
As oppposite to checksum algorithms, this tool is fast but does not output a fingerprint of the content.
It can be run on multiple file to check data alignment. 

``` 
user@host:~$ ./fileprobe.py /boot/initrd.img-6.1.0-43-cloud-amd64
File size: 15238482 bytes
Sample 01 | offset=           0 | hex=28 b5 2f fd 84 60 00 54 65 03 | ascii=(./..`.Te.
Sample 02 | offset=     1693164 | hex=64 ce e4 ee 7e ac cd 8f 41 27 | ascii=d...~...A'
Sample 03 | offset=     3386329 | hex=f1 3c 67 45 51 67 a0 a9 b1 02 | ascii=.<gEQg....
Sample 04 | offset=     5079493 | hex=c5 ca 82 11 15 7e 6d 0b 57 ae | ascii=.....~m.W.
Sample 05 | offset=     6772658 | hex=05 77 d5 33 e3 4a 4d 2c 97 3c | ascii=.w.3.JM,.<
Sample 06 | offset=     8465822 | hex=9c bc da 83 66 46 b0 5c 14 17 | ascii=....fF.\..
Sample 07 | offset=    10158987 | hex=8c 09 0c 9f f9 d7 ca 8f ac b9 | ascii=..........
Sample 08 | offset=    11852151 | hex=46 8f c4 76 28 d4 70 3e ba b8 | ascii=F..v(.p>..
Sample 09 | offset=    13545316 | hex=e5 c9 63 88 46 df 41 37 37 d8 | ascii=..c.F.A77.
Sample 10 | offset=    15238481 | hex=dd                            | ascii=.
``` 

## MajorityBits
This tool aims at building one valid file from 3 files containing some random bit flips. 
It will produce the output file bit by bit. Each output bit is compute from the 3 corresponding input bits by taking the majority value.
As a consequence, the target file should be download 3 times prior running the tool.
Disclaimer: The tool does not rely on any integrity control mechanism and does not guarantee the integrity of the output file. Integrity has to be valided using regular hashing or sigining algorithms.