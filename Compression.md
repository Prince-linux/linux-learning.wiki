
In digital signal processing, data compression, source coding, or bit-rate reduction involves encoding information using fewer bits than the original representation. Compression can be either lossy or lossless. Lossless compression reduces bits by identifying and eliminating statistical redundancy. No information is lost in lossless compression. Lossy compression reduces bits by identifying unnecessary information and removing it. The process of reducing the size of a data file is referred to as data compression. In the context of data transmission, it is called source coding (encoding done at the source of the data before it is stored or transmitted) in opposition to channel coding.

##Usage
Compression is useful because it helps reduce resource usage, such as data storage space or transmission capacity. Because compressed data must be decompressed to use, this extra processing imposes computational or other costs through decompression; this situation is far from being a free lunch. Data compression is subject to a space–time complexity trade-off. For instance, a compression scheme for video may require expensive hardware for the video to be decompressed fast enough to be viewed as it is being decompressed, and the option to decompress the video in full before watching it may be inconvenient or require additional storage. The design of data compression schemes involves trade-offs among various factors, including the degree of compression, the amount of distortion introduced (when using lossy data compression), and the computational resources required to compress and uncompress the data.

filename|orig size|gzip size|gzip%|gzip/gunzip time|bzip2 size|bzip2%|bzip2/bunzip2 time|xz size|xz%|xz/unxz|    
--------|---------|---------|-----|----------------|----------|------|------------------|-------|---|-------|
**GPL -3 ** | 35k | 12k     |     |real  0m0.030s |11K | |real 0m0.031s |12K | |real 0m0.059s |
        |         |         |     |real  0m0.020s | | |real  0m0.005s | | | real 0m0.005s     |
Lorenzo.odt | 9.9K | 7.4K | |real 0m0.016s | 8.0k | |real 0m0.010s |7.3K | |real 0m0.018s |
            |      |      | |real 0m0.006s |      | |real 0m0.003s | | | real 0m0.004s |
gems.png |77K |75K | |real 0m0.023s |76K | |real 0m0.023s |76K | |real 0m0.038s |
         | | | |real 0m0.007s | | |real	0m0.010s | | | real 0m0.015s |
39.flv |312M |291M | |real 0m20.479s |275M | |real 0m59.010s |255M | |real 3m20.046s
                |   | | |real 0m3.388s | | |real 0m37.528s | | |real 0m20.735s |
Koda nkwa boodooo.mp3 |5.8M |5.8M | |real 0m0.365s |5.8M | |real 0m1.336s |5.8M | | real 0m2.459s|
       |   |  |  |real 0m0.062s | | |real 0m0.719s | | |real 0m0.259s|
nano-jfp.pdf |212K |191K | |real 0m0.041s |191K | |real	0m0.049s |189K | |real 0m0.083s |
           |  | |  |real 0m0.010s | | |real 0m0.021s | | | real	0m0.020s |
Tank.svg |44K |5.4K | |real 0m0.018s |5.1K | |real 0m0.012s |4.5K | |real 0m0.028s |
         |  |   |   |real 0m0.005s | | | real 0m0.004s | | |real 0m0.004s |
vim.basic | 1.8M |970K | |real 0m0.179s|910K | |real 0m0.235s |819K | |real 0m0.988s |
         |   |  |  |real 0m0.034s | | |real 0m0.148s | | |real 0m0.077s |
joselyn-Dumas.jpg |202K |189K | |real 0m0.038s|190K | |real 0m0.050s |190K | |real 0m0.078s |
     |  | |  |real 0m0.010s | |  |real 0m0.026s | | |real	0m0.017s |
look better dvd.avi |701M |697M | |real	0m44.761s |695M | |real	2m51.642s |695M | |real	7m19.571s | 
              |  |   |  |real	0m7.536s | | |real 1m34.452s  | | |real	0m38.965s | 

###Summary 
Some files take longer minutes and seconds to compress especially with large files and also with the xz compression tool. With other files too uncompressing   takes lesser minutes and seconds.


 

 
 
                             
                             