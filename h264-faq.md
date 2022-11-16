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

profile-level-id是16进制表示的3个字节的整数，按顺序分成3个字节，每个字节分别表示不同的含义, 例如 profile-level-id=42e01f

* profile_idc:  0x42 = 66 -- Baseline Profile (BP, 66)
* profile-iop:  constraint_set{0,1,2,3,4,5}_flag，2 reserved bits 0
  - 前6位分别是
    - constraint_set0_flag, 
    - constraint_set1_flag, 
    - constraint_set2_flag, 
    - constraint_set3_flag, 
    - constraint_set4_flag, 
    - constraint_set5_flag, 
  - 最后两位为保留位 
* level_idc: 0x1f = 31， Level 3.1



Profile | profile_idc (16进制) | profile-iop (2进制)
-- | -- | --
CB | 42 (B) | x1xx0000
CM | 4D (M) | 1xxx0000
CE | 58 (E) | 11xx0000
B | 42 (B) | x0xx0000
B | 58 (E) | 10xx0000
M | 4D (M) | 0x0x0000
E | 58 | 00xx0000
H | 64 | 00000000
H10 | 6E | 00000000
H42 | 7A | 00000000
H44 | F4 | 00000000
H10I | 6E | 00010000
H42I | 7A | 00010000
H44I | F4 | 00010000
C44I | 2C | 00010000


note

### Constrained Baseline Profile (CBP, 66 with constraint set 1)
Primarily for low-cost applications, this profile is most typically used in videoconferencing and mobile applications. It corresponds to the subset of features that are in common between the Baseline, Main, and High Profiles.

### Baseline Profile (BP, 66)

Primarily for low-cost applications that require additional data loss robustness, this profile is used in some videoconferencing and mobile applications. 

This profile includes all features that are supported in the Constrained Baseline Profile, plus three additional features that can be used for loss robustness (or for other purposes such as low-delay multi-point video stream compositing). The importance of this profile has faded somewhat since the definition of the Constrained Baseline Profile in 2009. All Constrained Baseline Profile bitstreams are also considered to be Baseline Profile bitstreams, as these two profiles share the same profile identifier code value.

#### Profile
* CB: Constrained Baseline profile,
* B: Baseline profile,
* M: Main profile,
* E: Extended profile,
* H: High profile,
* H10: High 10 profile,
* H42: High 4:2:2 profile,
* H44: High 4:4:4 Predictive profile,
* H10I: High 10 Intra profile,
* H42I: High 4:2:2 Intra profile,
* H44I: High 4:4:4 Intra profile,
* C44I: CAVLC 4:4:4 Intra profile

### max-recv-level
### max-mbps
max-mbps表示每秒钟能处理的最大宏块数量。
### max-smbps
### max-fs
max-fs表示接收端能够解码的一帧图像的最大尺寸，这个尺寸用这帧图像包含的宏块数来量化，即max-fs的数值。720p的max-fs典型值是3600, 1080p的max-fs典型值是8100。
### max-cpb
### max-dpb
### max-br
max-br表示最大比特率，对VCL HRD参数是以1000bit为单位，对NAL HRD参数是以1200bit为单位。例子中max-br=1500，表示VCL HRD参数的最大比特率是1500 kbits/s，NAL HRD参数的最大比特率是1800 kbits/s。

### redundant-pic-cap
### use-level-src-parameter-sets 
### in-band-parameter-sets
### level-asymmetry-allowed
### packetization-mode

packetization-mode表示图像数据包分拆发送的方式。

- 0: Single NAL (Network Abstraction Layer)，每帧图像数据全部放在一个NAL单元传送；
- 1: Not Interleaved，每帧图像数据被拆放到多个NAL单元传送，这些NAL单元传送的顺序是按照解码的顺序发送；
- 2: Interleaved，每帧图像数据被拆放到多个NAL单元传送，但是这些NAL单元传送的顺序可以不按照解码的顺序发送

实际上，只有I帧可以被拆分发送，P帧和B帧都不能被拆分发送。所以如果packetization-mode=1，则意味着I帧会被拆分发送。

### sprop-interleaving-depth

### sprop-deint-buf-req
### deint-buf-cap
### sprop-init-buf-time
### sprop-max-don-diff
### max-rcmd-nalu-size
### sar-understood 
### sar-supported

