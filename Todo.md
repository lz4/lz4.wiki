 * cli : --help and --version should write to stdout
 * lz4io : check for write error on close (/dev/full)
 * Move default block mode to 64 KB linked blocks 
   - definitely future (v2?), as it would break implementations which only support independent blocks.
 * replace ERROR_GENERIC with more specific error messages within lz4frame
 * implement error codes within lz4.c
   + similar to lz4f or zstd
   - but seems very hard without breaking API. Might be a future (v2?) topic
 * remove or reduce parsing restrictions in LZ4 decoder
   + but not in LZ4 encoder yet
 * new implementation of LZ4_decompress_partial(), able to stop at exactly requested limit
 * more fuzzer tests using afl
 * Add mingw and cygwin test on Appveyor
    + Use Takayuki's contribution
    + Then, add multiple Visual versions
 * fast hash for ARM (requires an ARM target to measure)
 * add simple "one-pass" lz4frame decoder
 * lz4frame should support block checksum (spec 1.5.1)
 * Fullbench : should work "out of the box", using synthetic data (datagen)
   - with configurable generated size
 * Integrate `LZ4_compress_fast()` modes into lz4frame
   - using negative compression levels
   - integrate into cli too ? how ? -0 ?
 * More efficient FCS content size format => 1 & 2 bytes
   - start by enabling decoder, then a few versions later, the encoder
     as it is supposed to be triggered automatically

### Research
 * universal U16
 * reduce performance difference at `-O2` setting
   + looks fine on most targets. Remains gcc 4.x
 * lz4 hc : special mode, to use less memory;
   + especially for external dictionary mode
   + end dictionary on 64KB border
 * lz4frame decompression context : parameter to limit max possible memory ?
 * Add Carlo Medas intermediate compression mode
 * LZ4 for Windows : update version & installer
 * New block checksum mode ?
   - block content checksum ?
 * Multi-threaded compression (lz4io) ?
 * LZ4F_compressBlockBound() ? useful ?