# FAQ

### Is it safe to run?
It's built for trusted home and office networks. By default the firewall rule only lets in
local network addresses. The page has **no password and no encryption**, so don't expose it to
the internet. Read the [security warning](https://github.com/nscarritt/SRRVRR/blob/main/README.md#security-warning-public-ip-addresses)
before changing that.

### Does it send my data anywhere?
No. It reads Windows performance counters locally and serves them to browsers on your network.
The page needs no internet access: logos and icons are built into the script.

### Why does it need administrator rights?
To add its firewall rule (so other PCs can reach the page) and to measure network use per
process. Without them it still runs, but only `http://localhost:<port>` works on that machine.

### Can I use it at work or in a product?
It's licensed under the [PolyForm Noncommercial License 1.0.0](https://github.com/nscarritt/SRRVRR/blob/main/LICENSE): personal, hobby,
research, charity, school and public-body use are allowed; commercial use is not.

### Something doesn't work
Check [Troubleshooting](https://github.com/nscarritt/SRRVRR/blob/main/README.md#troubleshooting), then
[open an issue](https://github.com/nscarritt/SRRVRR/issues) with your Windows version and what
the startup window printed.
