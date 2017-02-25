## Current Status: Investigating

In order to load custom firmware on the Vector Watch, we must first understand how it works internally. This is usually done via de-compilation of existing firmware.

The best point of entry is the Android application, which should, at the very least, provide us with information on **where** to fetch update files (bootloader, kernel, possible user-space applications) which we can then de-compile.

If static de-compilation proves impossible (due to encryption etc), it may be required to dump firmware directly from the watch itself. This will quite possibly require dissassembly, which may or may not be a non-starter.

More information will be added here as investigation progresses.