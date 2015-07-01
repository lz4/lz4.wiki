 * maybe -DXXH_NAMESPACE should be in another variable than CFLAGS. CPPFLAGS maybe ?
 * fast hash for ARM (requires an ARM target to measure)
 * make a test, which proves coexistence of liblz4 with another library integrating xxHash
 * Move default block mode to 64 KB linked blocks (r132 ?)
 * Add mingw and cygwin test on Appveyor
   + Then, add multiple Visual versions
 * add simple "one-pass" lz4frame decoder
 * lz4frame should support block checksum (spec 1.5.1)
 * Update lz4 test programs (fuzzer) to newer function names 
 * Fullbench : should work "out of the box", using synthetic data (datagen)
   - with configurable generated size
 * Integrate `LZ4_compress_fast()` modes into lz4frame
   - using negative compression levels
   - integrate into cli too ? how ? -0 ?
 * More efficient FCS content size format => 1 & 2 bytes
   - start by enabling decoder, then a few versions later, the encoder
     as it is supposed to be triggered automatically

 * lz4 hc : special mode, to use less memory;
   + especially for external dictionary mode
   + end dictionary on 64KB border
 * lz4frame decompression context : parameter to limit max possible memory ?
 * Add Carlo Medas intermediate compression mode
 * LZ4 for Windows : update version & installer
 * New block checksum mode ?
   - block content checksum ?
 * Multi-threaded compression (lz4io) ?
