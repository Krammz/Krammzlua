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

## disrobe family peelers (dari docs GitHub 1-3-7/disrobe)
14 keluarga: IronBrew2, Prometheus, MoonSec V1/V2/V3, AztupBrew, DarkSec, Boronide, PSU, WeAreDevs, luaobfuscator.com, SLua, Hercules, Luraph.
Peeler --family: prometheus, moonsec-v1, moonsec-v2, moonsec-v3, ironbrew2, wearedevs, slua. Default auto.
MoonSec V3 + IronBrew2 butuh --i-have-authorization.
IronBrew2 2.7.0: devirtualizer parse dispatch chain -> permutasi opcode + XOR key -> decode constant pool -> lift ke Lua.
Prometheus Vmify: sampai 4 lapis dibuka sekali jalan.
MoonSec-shape recovery: pending sampel asli di upstream.

## Tool tambahan dari GitHub search
- tupsutumppu/MoonsecDeobfuscator (.NET 9): MoonSec V3 AST rewrite + bytecode devirtualization, mode -dev (Lua 5.1 bytecode) / -dis (disassembly). Opcode mapping custom->standar, key solving via NLua.
- 0x251/Prometheus-Deobfuscator: Prometheus + MoonSec V2/V3, pipeline 60+ langkah, pol.py.
- caomod2077/Deobfuscator-Luraph-V15 (Node): Luraph v15 Luau, sandbox emulator, decrypt constant, reconstruct control flow. v14 eksperimental.
- Prometheus-Deobfuscator terpasang ~/workspace/tools/prometheus-deobf (pol.py, butuh networkx+colorama). Tes 2026-12-20: jalan, output analisis saja, bukan script bersih.

## Aturan hasil (Krammz 2026-12-20)
- Script kekunci/obf masuk -> keluar script asli bersih total, code only, no penjelasan di dalam file.
- Dilarang kirim: register dump, trace mentah, hasil sebagian, masih obf.
- Urutan run: anti-stealer gate -> disrobe auto+family -> capture tracer -> trace sandbox 32/64 -> known-script -> engine decode.
- Kalo belum kebuka total: bilang belum kebuka, jangan kirim hasil obf-nya. No manual, no subagent background.
- Prometheus-DeobfuscatorV2 terpasang ~/workspace/tools/prometheus-deobf-v2 (+Prometheus clone). Tes 2026-12-20: jalan via luajit32 src/deob/cli.lua, output VM kita masih obf.
- mttsner/deobfuscator: devirtualizer IronBrew (Go), clone di ~/workspace/tools/ironbrew-deobf. Go 1.23.4 terpasang di ~/workspace/tools/go, binary hasil build ~/workspace/tools/ironbrew-deobf/ironbrew-deobf (2,8 MB) sudah jalan 2026-12-20: file non-IronBrew ditolak "couldn't get VM bytecode", belum ada sampel IronBrew asli buat tes kebuka total. Cara pakai: cd folder output lalu ironbrew-deobf <file.lua>, hasil out.luac di folder itu.

## Update 2026-12-20 (riset semua model + anti-tamper/VM)
- disrobe 0.10.6 catalog lua (16): IronBrew2 [full], Luau bytecode [full], Luraph [detect-only], sisanya [partial]: AztupBrew, Boronide, DarkSec, GLua, Hercules, luaobfuscator.com, MoonSec V1/V2/V3, Prometheus, PSU, SLua, WeAreDevs. Peeler --family hanya: prometheus, moonsec-v1/v2/v3, ironbrew2, wearedevs, slua. Keluarga partial tanpa peeler = detect + capture/trace route.
- Tes disrobe Prometheus di Skyz-Troll2 orig.lua: detected Prometheus confidence=80, 5 passes, 130 string, fully peeled=false, Vmify recovery refused (DR-LUA-0029), output pool string 2,7KB — BUKAN script bersih. Jangan klaim Prometheus Vmify tembus total dari disrobe.
- Tes disrobe decompile krammzlua-p32/64.luac: register lifter, string/struktur ketemu, argumen call 32-bit ada yang salah (v2_2 undefined) — hasil register, dilarang kirim sebagai script asli; pakai trace+rekonstruksi/known-script.
- Capture tracer diperkuat (backup capture.lua.bak-antitamper-20261220): debug.getinfo palsu what=Lua + sethook no-op + traceback/getupvalue/getlocal stub, loadfile/dofile dicatat, wait limit 100000 (anti busy-loop while true wait(0)). Tes: loader sintetis payload 93B tertangkap, anti-tamper sintetis 24B tertangkap, anti-debug getinfo+sethook payload 43B tertangkap, moonsec-test krammzlua-p-obf.lua payload 263B IDENTIK byte-per-byte dengan sumber asli /p dan selesai cepat (sebelumnya hang di main loop). Bot Discord memakai file capture.lua yang sama per-run, tanpa restart.
- Anti-tamper Prometheus (UseDebug): cek debug.sethook line consistency, fungsi inti (pcall/string.char/debug.getinfo/string.dump) harus C function + tanpa upvalue + tidak bisa di-dump, traceback integrity, error message validation, metatable __tostring trap; gagal = infinite loop. Capture tracer yang mengganti load/loadstring bisa ketahuan cek ini — kalau payload tidak tertangkap + script hang/loop, curigai anti-tamper, jalur berikutnya static peel (disrobe family) bukan paksa trace.
- Tool clone tapi BELUM di-run (execution-risk check berhenti, butuh izin eksplisit Krammz setelah penjelasan): caomod2077/Deobfuscator-Luraph-V15 di ~/workspace/tools/luraph-v15-deobf, tupsutumppu/MoonsecDeobfuscator commit 2afe5d8 di ~/workspace/tools/moonsec-deobf/repo (net9.0, output Lua 5.1 bytecode/disassembly -dev/-dis, tetap butuh decompiler lanjutan; dotnet belum terpasang), luajit-decompiler-v2 (marsinator358) di ~/workspace/tools/luajit-decompiler-v2. Semua belum terbukti, jangan klaim tembus.
- Luraph di disrobe hanya detect-only; belum ada sampel Luraph/IronBrew/AztupBrew/DarkSec/Boronide/PSU/SLua/Hercules asli buat tes kebuka total.
- Marker keluarga (riset 2026-12-20): AztupBrew banner fork IronBrew2 v2.7.2 + LZW base36, jalur peeler ironbrew2; Boronide banner Boronide Premium v0.5.0-0.6.4 + gsub('(.*)',fn) bootstrap; PSU string "obfuscated using PSU Obfuscator 4.0.A psu.dev" di dalam kode; Hercules zeusssz open-source v2.0.1, disrobe grader 14/15 recover identik (gagal tier VMGenerator maximum), clone ~/workspace/tools/hercules-obfuscator belum di-run; DarkSec tidak ada marker/tool publik terverifikasi, jangan karang; SLua = Unity binding bytecode standar, peeler --family slua ada.
- Deteksi disrobe struktural bukan banner: banner sintetis aztup/boronide/psu/darksec/hercules semua DR-LUA-0021 signature not found.
- LuaJIT .luac: disassembly luajit -bl (dengan LUA_PATH) lebih dipercaya daripada decompile disrobe (bug register argumen). unluac Java hanya bytecode Lua standar, bukan LuaJIT. Kandidat decompiler: marsinator358/luajit-decompiler-v2 clone belum build (execution-risk, butuh izin), unluac-rs klaim LuaJIT 2.1 fase testing.
- Luraph v15 tool caomod2077 target Roblox Luau (LPH_ENCSTR/LPH_CRASH, bin/luau.exe Windows) — tidak applicable MonetLoader LuaJIT kecuali file memang Luraph Luau; fixture sample/ ada tapi belum dijalankan.
- Catatan capture vs anti-tamper: debug.getinfo palsu what=Lua untuk semua fungsi bisa ketahuan cek C-function Prometheus; spoof harus konsisten per-fungsi. Belum diperbaiki, catat sebagai celah.

## Update run 2026-12-20 06:40 (izin "run terus izin terus")
- luajit-decompiler-v2 TERBUKTI: build Linux port di ~/workspace/tools/luajit-decompiler-v2/luajit-decompiler-v2 (source asli Windows-only, shim di linux-port/). Tes krammzlua-p32/64.luac: output bersih identik satu sama lain, beda sumber asli cuma BOM+format; recompile luajit -b -s hasil decompile = bytecode identik persis 32+64. Pakai flag -s -f, buang BOM. Ini decompiler .luac utama sekarang, di atas disrobe register lifter.
- Capture tracer getinfo diperbaiki per-fungsi (backup capture.lua.bak-getinfo-20261220): fungsi C asli + hook/stub dilaporkan what=C nups=0, fungsi Lua target apa adanya, string.dump gagal untuk C/hook dan jalan untuk Lua. Tes anti-tamper sintetis lolos semua assert, payload krammzlua-p-obf 263B tetap IDENTIK sumber asli.
- Hercules sampel sendiri (263B -> 374.918B default semua modul): disrobe detect Hercules 0.97 tapi deobfuscate DR-LUA-0021 gagal, decompile dialect gagal; capture hanya tangkap 1 layer bytecode VM (187KB), payload bersih tidak pernah load(), mati math.tointeger nil di LuaJIT. Hercules BELUM tembus; sampel di ~/workspace/hercules-sample/.
- Luraph v15 tool BELUM di-run: bin/luau.exe Windows PE32+, binary Linux bin/luau+bin/luau-ast tidak ada di repo; perlu Luau Linux + konfirmasi baru. Target Roblox Luau, bukan MonetLoader.
- MoonsecDeobfuscator BELUM build: dotnet SDK 9.0.321 jalan dari /var/tmp/dotnet-sdk (ephemeral), restore NuGet timeout NU1301 api.nuget.org, approval retry timed out. Partial rusak ~/workspace/tools/dotnet dihapus. -dev/-dis belum tes.
