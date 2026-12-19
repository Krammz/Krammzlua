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

## Pipeline total (2026-12-20)
Urutan: anti-stealer gate -> disrobe deobfuscate -> disrobe decompile -> capture tracer (hook load/loadstring, tangkap payload) -> trace sandbox luajit32/64 -> known-script mapping -> engine analyzeBuffer.
Kirim hanya script asli bersih total, code saja. Dilarang kirim register dump/trace mentah/sebagian/masih obf.
No manual, no antrean. Sama di chat dan Discord #deobfuscator.

## Terbukti tembus
- Yasugami/Encrypt By Yasu: capture tracer tangkap payload load() bersih (spgun_segel -> YasgunCommand /yasgun /yasbypass)
- LuaObfuscator.com Alpha 0.10.9: trace + rekonstruksi (Airbrake V1/V2)
- MoonSec V3: layer-1 string table + trace (Kenji Menu, AUTO_PENAMBANG)
- Prometheus/WeAreDevs: string table dibuka penuh (Skyz-Troll2)
- LuaJIT 32/64: decompile + trace identitas (VoiceChanger 2.4, No Spread /ks, IkanCPRP /kikan)
- Loader download: capture tracer
- Hex/Base64/RC4/XOR/escape: engine decode

## Belum tembus total
- VM blob custom (UltraFuck_Crack, 549KB, 3 string polos)
- Luraph/IronBrew2/AztupBrew/DarkSec/Boronide/PSU/SLua/Hercules/MoonSec V1-V2: dikenali disrobe, belum sampel tes
