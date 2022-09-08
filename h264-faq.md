# Signal

## format parameters

Attribute | Description
-- | --
packetization-mode=1 | Values (0,1,2)0 = a single NALU packet sent in an RTP packet, no fragments1= multiple NALUs can be sent in decoding order. Fragments allowed2= multiple NALUs can be sent out of decoding order. Fragments allowedThe negotiated packetization mode for the call must be symmetrical
max-mbps=245000 | Max Decoding speed = Max Macroblocks/sec = 245000 (Baseline profile level 2.2 value = 20250)
max-fs=9000 | Max Frame Size = 9000 Macroblocks (Baseline profile level 2.2 value = 1620)
max-cpb=200 | Max Coded Picture Buffer size = 200 kbits (Baseline profile level 2.2 value = 4 kbits)
max-br=5000 | Max video bit rate = 5000 kbps, Baseline profile level 2.2 value = 4000 kbps
max-rcmd-nalu-size=3456000 | Max NALU packet size (bytes) that the receiver can handle
max-smbps=245000 | Max Static Macroblock processing rate – macroblocks/second
max-fps=6000 | Max Frames Per Second in 1/100s of a frame/second = 60 fps (Baseline profile level 2.2 value = 30 fps)


### profile-level-id
### max-recv-level
### max-mbps
### max-smbps
### max-fs
### max-cpb
### max-dpb
### max-br
### redundant-pic-cap
### use-level-src-parameter-sets 
### in-band-parameter-sets
### level-asymmetry-allowed
### packetization-mode
### sprop-interleaving-depth
### sprop-deint-buf-req
### deint-buf-cap
### sprop-init-buf-time
### sprop-max-don-diff
### max-rcmd-nalu-size
### sar-understood 
### sar-supported