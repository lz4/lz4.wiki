 * Update lz4frame with newer lz4 function names `LZ4_compress_safe()`
 * LZ4F_compressFrame() : content size is currently default, should it be disabled ?
 * lz4frame should support block checksum
 * Fullbench : should work "out of the box", using synthetic data (datagen)
   - with configurable generated size
 * Move default block mode to 64 KB linked blocks (r130 ?)
 * More efficient FCS content size format => 1 & 2 bytes
   - start by enabling decoder, then a few versions later, the encoder
 * `LZ4_compress_fast()` mode ?
   - integrate into lz4frame ?
      + requires LZ4_compress_fast_continue() ?
   - integrate into cli 
      + -0 ?

 * lz4frame decompression context : parameter to limit max possible memory ?
 * Add Carlo Medas intermediate compression mode
 * LZ4 for Windows : update version & installer
 * New block checksum mode ?
   - block content checksum ?
 * Multi-threaded compression (lz4io) ?

