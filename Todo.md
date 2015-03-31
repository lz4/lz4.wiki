 * Move default block mode to 64 KB linked blocks (r129 ?)
 * Make sparse file support default
 * More efficient FCS content size format => 1 & 2 bytes
 * Fullbench : should work "out of the box", using synthetic data (datagen)
   - with configurable generated size
 * New Homepage (on Github, see #55)

 * lz4frame decompression context : option to limit max allocated memory (buffers size) ?
 * Add Carlo Medas intermediate compression mode
 * LZ4 for Windows : update version & installer
 * New block checksum mode ? (linked block mode)
 * Multi-threaded compression (lz4io) ?
 * Faster compression mode ? -c0 ?
