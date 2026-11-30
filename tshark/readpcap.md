```
tshark -r 0.pcap

tshark -r 0.pcap -n -T fields -e frame.time -e ip.src -e ip.dst -e http.request.uri 
tshark -r 0.pcap -Y http.request
// only ftp
tshark -r 0.pcap -O ftp
```