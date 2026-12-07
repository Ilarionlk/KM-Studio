# Kindle Manga MTP helper

The code in mtp.c and the Kindle Manga compatibility patch for libmtp are licensed LGPL-2.1-or-later. The standalone binary statically links libmtp 1.1.23 and libusb 1.0.30. The unmodified upstream source archives, patch files, source license notices, and scripts for rebuilding and running the regression checks are included in the source bundle. The patch for libmtp 1.1.23 excludes USB reset-on-close for Amazon 1949:9981 and fixes ObjectInfo 64-bit size detection while preserving standard PTP CloseSession and USB interface release.

To rebuild from the bundled sources, keep the included `TransferWorker/`, `Scripts/`, and `.build/transfer-deps/` layout, then run `Scripts/build-transfer.sh` with Apple Silicon Command Line Tools. Run `Scripts/test-libmtp-patches.sh` for the hardware-free regression checks. The helper output is `.build/transfer-deps/kindle-mtp`.

Sources: https://github.com/libmtp/libmtp/tree/v1.1.23 and https://github.com/libusb/libusb/tree/v1.0.30.
