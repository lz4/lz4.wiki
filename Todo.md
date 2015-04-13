 * Make sparse file support default
 * Fullbench : should work "out of the box", using synthetic data (datagen)
   - with configurable generated size
 * Move default block mode to 64 KB linked blocks (r129 ?)
 * lz4frame should support block checksum
 * More efficient FCS content size format => 1 & 2 bytes
 * lz4 -c0 => fast mode ?
   - integrate into lz4frame ?
      + requires LZ4_compress_fast_continue() ?

 * lz4frame decompression context : limit max allocated memory (buffers size) ?
 * Add Carlo Medas intermediate compression mode
 * LZ4 for Windows : update version & installer
 * New block checksum mode ? (linked block mode)
 * Multi-threaded compression (lz4io) ?
 * Faster compression mode ? -c0 ?
