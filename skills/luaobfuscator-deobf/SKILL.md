# LuaObfuscator.com Deobf (Alpha 0.10.9)

## Recognition
- Header ASCII art "LuaObfuscator.com (Alpha 0.10.9) ~ Much Love, Ferib", or
- Source starts: local v0=string.char;local v1=string.byte;local v2=string.sub;local v3=bit32 or bit;local v4=v3.bxor
- XOR string decoder function with _G.Cs table, then VM interpreter with encrypted constant pool.
- disrobe (GitHub 1-3-7/disrobe) does NOT recognize this family; signature check fails.
- Capture tracer (load/loadstring hook) gets 0 captures: payload is VM-internal, never load()ed as source.

## Method (proven on Airbrake_ByAbiel_V1.lua, 229 KB)
1. Static: extract XOR decoder, decode string table.
2. Sandbox trace with LuaJIT 32-bit non-GC64 (~/workspace/tools/luajit32), stub SAMP/mimgui/ffi, record registered commands, requires, ffi.cdef, packet hooks.
3. Read VM instructions for logic that trace cannot reach.
4. Reconstruct clean functional script; mark verified vs inferred in analysis notes, deliver code-only file.
5. Anti-stealer gate first: webhook/dialog-password/keylog scan; blocked md5 list in ~/MEMORY.md always refused.

## Known samples
- Airbrake_ByAbiel_V1.lua md5 98aa8d3b6a69d82bca3e9ae1aa78e502 — reconstructed, ~/workspace/deobf/airbrake/
- Airbrake_V2_ByAbiel.lua md5 09626ab9cd94a3474590a62a7f3b8127 — same family, 51 KB, manual queue
