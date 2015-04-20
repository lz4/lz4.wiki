 * Update lz4frame with newer lz4 function names (`LZ4_compress_safe()`)
 * Fullbench : should work "out of the box", using synthetic data (datagen)
   - with configurable generated size
 * Move default block mode to 64 KB linked blocks (r130 ?)
 * lz4frame should support block checksum
 * LZ4F_compressFrame() : content size is currently default, should it be disabled ?
 * More efficient FCS content size format => 1 & 2 bytes
 * lz4 -c0 => fast mode ?
   - integrate into lz4frame ?
      + requires LZ4_compress_fast_continue() ?

 * lz4frame decompression context : parameter to limit max possible memory ?
 * Add Carlo Medas intermediate compression mode
 * LZ4 for Windows : update version & installer
 * New block checksum mode ?
   - block content checksum ?
 * Multi-threaded compression (lz4io) ?

