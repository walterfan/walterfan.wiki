# Tshark

## How to read and dump the content of pcap file?
```
tshark -T ek -j “rtp" -P -V -x -r /tmp/test.pcap > file.json

tshark -P -V -x -2 -T json -j rtp -a packets:1000 -R "rtp.ssrc==0x8ab92fad" -r ./test_0927_1627.pcap


```