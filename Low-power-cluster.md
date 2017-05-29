Gateway host: avoton1 (IP: 172.16.11.224)

|Hostname|Hostname 10Gb/s|ISA|Microarchitecture(Platform)/litho|CPU|Freq(GHz)|Cores|Cache(MB)|Memory(GB)|Ubuntu|TDP|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
xeond{1,2,3,4}|xeond{1,2,3,4}hs|x86_64|Broadwell/14nm|[Xeon D-1540](https://ark.intel.com/products/87039/Intel-Xeon-Processor-D-1540-12M-Cache-2_00-GHz)|2.0(2.60)|8(16)|12|16|16.04.2|45W|
avoton{2,3,4}|avoton{2,3,4}hs|x86_64|Silvermont(Avoton)/22nm|[Atom C2750](https://ark.intel.com/products/77987/Intel-Atom-Processor-C2750-4M-Cache-2_40-GHz)|2.40(2.60)|8|4|16|16.04.1|20W|
n3700-0{0,2}|-|x86_64|Airmont(Braswell)/14nm|[Pentium N3700](https://ark.intel.com/products/87261/Intel-Pentium-Processor-N3700-2M-Cache-up-to-2_40-GHz)|1.60(2.40)|4|2|8|16.04.2|6W|
n3710-0{1,2}|-|x86_64|Airmont(Braswell)/14nm|[Pentium N3710](https://ark.intel.com/products/91830/Intel-Pentium-Processor-N3710-2M-Cache-up-to-2_56-GHz)|1.60(2.56)|4|2|8|16.04.2|6W|
j4205-0{1,2}|-|x86_64|Goldmont(Apollo Lake)/14nm|[Pentium J4205](https://ark.intel.com/products/95591/Intel-Pentium-Processor-J4205-2M-Cache-up-to-2_6-GHz)|1.50(2.60)|4|2|8|16.04.2|10W|
jetson-k1-0{1,2,3,4,5,6,7,8}|-|ARM_v7(32bit)|A15/28nm|[Tegra k1](http://www.nvidia.com/object/tegra-k1-processor.html)|2.30|4|?|2|14.04.3|10W|
jetson-x1-0{1,2,3,4}|-|ARM_v8(64bit)|A57/28nm|[Tegra k1](http://www.nvidia.com/object/tegra-k1-processor.html)|1.73|4|2|2|16.04|10W|