# Experimental GenieZone idle hints

Build with tools/build-gzvm-arm64 normal for the Linux lab. For DroidVM use
the Android device build with android_display and geniezone. The Linux binary
does not supply Android display services.

On explicit arm64 GenieZone, 4096 MiB and IDs 0..7, a worker waits 110 s
and checks the full idle stub installed by GZVM_IDLE_HINT=TRUE firmware
for ARM64 Windows 26100.4349. Use GZVM_IDLE_HINT=0 in the crosvm environment
to opt out. A missing signature leaves the vCPU run loop unthrottled.

Guest counters are sampled from 0x100e20220 + 64 * id. They are advisory.
A change causes a normal vCPU kick and a 12 ms requested sleep. Interrupts
and timer deadlines may be delayed, especially under contention. Host
scheduling can lengthen the wait. A wake from this policy is not S3 resume.
Validate with desktop input, timing and workload measurements. The change
does not implement a kernel fix or measure battery energy.
