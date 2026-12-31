# Pixelman

Automatic updates for PixelPost 8.1 Catman Midnight. The ESP32 checks this repository on first connection and daily at 4 AM in Birmingham, Alabama.

Keep the signed manifest at `updates/midnight/latest.bin` and the encrypted application files at `updates/midnight/<build>.enc` on the `main` branch. Publish each new numbered file and the matching manifest in the same commit.

Keep signing keys, project ZIPs, Wi-Fi settings and raw firmware private.
