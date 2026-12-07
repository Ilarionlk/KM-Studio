# Third-party notices — KM Studio 1.0.0 (win-arm64)

Оригинальные тексты лицензий лежат в каталоге LICENSES/ рядом с этим файлом.
Контрольные суммы — в SHA256SUMS.txt. Реестр версий и способов связывания ниже.

## libarchive 3.8.11
- License: BSD-2-Clause AND BSD-3-Clause AND LicenseRef-libarchive-per-file
- Linkage: static
- Texts: LICENSES/libarchive-COPYING.txt

## liblzma (XZ Utils) 5.8.4
- License: 0BSD
- Linkage: static
- Texts: LICENSES/liblzma-COPYING.txt

## zlib 1.3.1
- License: Zlib
- Linkage: static
- Texts: LICENSES/zlib-LICENSE.txt

## Swift runtime/toolchain libraries 6.4.3
- License: Apache-2.0
- Linkage: dynamic
- Texts: LICENSES/swift-LICENSE.txt

## Foundation ICU (_FoundationICU) ICU 76.1 (swift-6.4.3 Windows toolchain; verified from _FoundationICU.dll: icudt76 data name + 76.1 version strings; repo README matrix says 74.0 — binary evidence prevails)
- License: Unicode-DFS-2016 AND Apache-2.0
- Linkage: dynamic
- Texts: LICENSES/foundation-icu-LICENSE.md

## Avalonia UI (все managed-пакеты 12.2.1) 12.2.1
- License: MIT
- Linkage: managed
- Texts: LICENSES/avalonia-licence.md

## MicroCom.Runtime 0.11.7
- License: MIT
- Linkage: managed
- Texts: LICENSES/microcom-LICENSE.txt

## Tmds.DBus.Protocol 0.94.1
- License: MIT
- Linkage: managed
- Texts: LICENSES/tmds-dbus-COPYING.txt

## SkiaSharp (managed) 3.119.4
- License: MIT
- Linkage: managed
- Texts: LICENSES/skiasharp-LICENSE.md

## HarfBuzzSharp (managed) 8.3.1.3
- License: MIT
- Linkage: managed
- Texts: LICENSES/harfbuzzsharp-LICENSE.md

## Avalonia.Angle.Windows.Natives (libEGL/libGLESv2) 2.1.27548.20260419
- License: BSD-3-Clause AND Apache-2.0
- Linkage: dynamic
- Texts: LICENSES/avalonia.angle.windows.natives__LICENSE

## SkiaSharp.NativeAssets.Win32 (libSkiaSharp) 3.119.4
- License: MIT AND BSD-3-Clause
- Linkage: dynamic
- Texts: LICENSES/skiasharp.nativeassets.win32__LICENSE.txt, LICENSES/skiasharp.nativeassets.win32__THIRD-PARTY-NOTICES.txt

## HarfBuzzSharp.NativeAssets.Win32 (libHarfBuzzSharp) 8.3.1.3
- License: MIT AND Old-MIT
- Linkage: dynamic
- Texts: LICENSES/harfbuzzsharp.nativeassets.win32__THIRD-PARTY-NOTICES.txt, LICENSES/harfbuzzsharp.nativeassets.win32__LICENSE.txt

## PDFium (pdfium.dll) 160.0.8193.0 (chromium/8193)
- License: BSD-3-Clause AND Apache-2.0
- Linkage: dynamic
- Texts: LICENSES/pdfium-LICENSE.txt, LICENSES/pdfium-DEPS.txt

## PDFium prebuilt packaging (bblanchon/pdfium-binaries) chromium/8193
- License: MIT
- Linkage: packaging
- Texts: LICENSES/LICENSE-packaging-MIT.txt

## PDFium vendored third_party (agg23, bigint, cpu_features, dragonbox, fast_float, fp16, freetype, harfbuzz, highway, lcms, libopenjpeg, libtiff, llvm-libc, Noto fonts) chromium/8193
- License: per-component
- Linkage: static-in-pdfium
- Texts: LICENSES/pdfium-highway-LICENSE, LICENSES/pdfium-NotoSansBengali3-LICENSE, LICENSES/pdfium-NotoSansBengali3-LICENSE, LICENSES/pdfium-fp16-LICENSE, LICENSES/pdfium-NotoSansCJK-LICENSE, LICENSES/pdfium-NotoSansBengali2-LICENSE, LICENSES/pdfium-agg23-copying, LICENSES/pdfium-bigint-LICENSE, LICENSES/pdfium-agg23-README.pdfium, LICENSES/pdfium-bigint-README.pdfium

## PDFium DEPS externals (abseil, brotli, icu, libjpeg_turbo, libc++, libc++abi, libpng, zlib, skia, angle, partition_alloc, highway) chromium/8193 DEPS revisions
- License: per-component
- Linkage: static-in-pdfium
- Texts: LICENSES/pdfium-ext-highway-LICENSE, LICENSES/pdfium-ext-zlib-LICENSE, LICENSES/pdfium-ext-highway-LICENSE, LICENSES/pdfium-ext-zlib-LICENSE, LICENSES/pdfium-ext-libjpeg_turbo-LICENSE.md, LICENSES/pdfium-ext-libcxx-LICENSE.TXT, LICENSES/pdfium-ext-libcxxabi-LICENSE.TXT, LICENSES/pdfium-ext-libpng-LICENSE, LICENSES/pdfium-ext-zlib-chromium-LICENSE, LICENSES/pdfium-ext-skia-LICENSE, LICENSES/pdfium-ext-angle-LICENSE, LICENSES/pdfium-ext-abseil-cpp-LICENSE, LICENSES/pdfium-ext-brotli-LICENSE, LICENSES/pdfium-ext-depot_tools-LICENSE, LICENSES/pdfium-ext-icu-LICENSE, LICENSES/pdfium-ext-libyuv-LICENSE, LICENSES/pdfium-ext-nasm-LICENSE, LICENSES/pdfium-ext-test_fonts-LICENSE, LICENSES/pdfium-ext-dragonbox-LICENSE-Apache2-LLVM, LICENSES/pdfium-ext-dragonbox-LICENSE-Boost, LICENSES/pdfium-ext-fast_float-LICENSE-APACHE, LICENSES/pdfium-ext-fast_float-LICENSE-BOOST, LICENSES/pdfium-ext-fast_float-LICENSE-MIT, LICENSES/pdfium-ext-partition_alloc-LICENSE, LICENSES/pdfium-ext-freetype-FTL.TXT, LICENSES/pdfium-ext-harfbuzz-COPYING

## Geologica 1.010 / Onest 2.001 / Sawarabi Gothic 20141215 bundled
- License: OFL-1.1
- Linkage: bundled-asset
- Texts: LICENSES/Geologica-OFL.txt, LICENSES/Onest-OFL.txt, LICENSES/SawarabiGothic-OFL.txt

## Hugeicons Free Stroke Rounded 4.4.0
- License: MIT
- Linkage: bundled-asset
- Texts: LICENSES/LICENSE.md

## Microsoft runtime components (.NET / VC++ / MsQuic)
- Условия и оригиналы: LICENSES/microsoft-*; анализ — docs/research/12.4b-parts/microsoft-terms.md
- .NET Windows: coreclr.dll и Microsoft.DiaSymReader.Native.* — .NET Library License; прочие бинарники — MIT; обязателен THIRD-PARTY-NOTICES runtime.
- VC++ app-local: права по VS 2022 Distributable Code + REDIST-список; отдельные redist-EULA ограничительны (LEGAL REVIEW REQUIRED).
