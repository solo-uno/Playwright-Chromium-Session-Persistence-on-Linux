# Playwright + Chromium Session Persistence on Linux

## Problem

Sessions do not persist between Playwright browser restarts even when both Playwright and the CLI share the same `--user-data-dir` profile directory.

## Root Cause

On Linux, Chromium encrypts cookies using a key stored in the system keyring (GNOME Keyring / KWallet). Accessing the keyring requires a running display server and an active D-Bus session — both present in a normal desktop session, both absent when Playwright launches Chromium headless as a background subprocess.

As a result, Playwright and desktop Chromium write cookies in incompatible encryption formats. Whichever process closes last overwrites the profile with its format, making the other process unable to read the cookies on next launch.

## Solution

Playwright headless Chromium automatically falls back to `--password-store=basic` when it cannot reach the keyring (no display, no D-Bus). No Playwright config changes are needed.

The only fix required is on the CLI side: always open the shared profile with `--password-store=basic`. This makes CLI Chromium write cookies in the same unencrypted format Playwright already uses by default. The user data dir stays the same — only the encryption mode on the CLI side changes.

## Scope

Affects all Linux systems with GNOME Keyring or KWallet. Applies to Chrome, Chromium, Brave, and Edge. Does not affect macOS or Windows.
