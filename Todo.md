 * Move default block mode to 64 KB linked blocks (r129 ?)
 * lz4frame : LZ4F_compressFrame should not need malloc(), at least for fast version
   - pretty difficult; might not be possible (at least, not without a specific code to maintain)
 * Document / Comment examples
 * Support content size
 * Fullbench : should work "right of the bow", using synthetic data (datagen)
   - with configurable generated size
 * CLI should support long symbols (--options)
 * Add Carlo Medas intermediate compression mode

 * LZ4 for Windows : update version & installer
 * New block checksum mode ? (linked block mode)
 * New frame content size modes ?
