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

## DroidVM dynamic placement

Set GZVM_PHONE_PLACEMENT=1 to opt in. The patched DroidVM daemon
translates gzvm_phone_placement=true for an 8-vCPU 4096 MiB GenieZone VM.
Upgrade the daemon and crosvm together. Older daemons ignore the new key.
The initial affinity is supplied by the profile. After acknowledgements from
all seven APs and 10 seconds, verify the idle code and spread the vCPUs.
After another 110 seconds and 15 seconds without virtio input, place vCPU 0
on host CPU 4 and vCPUs 1–7 on host CPU 1. The input counter is shared only
within a process. Use the unsandboxed DroidVM profile. Inspect the log for
applied=8 on each transition. This requires permission to set affinity on
all eight CPUs. The VM name has no effect on placement.

The earlier Linux ARM64 lab used the original profile name, firmware and initial mapping with
the launcher scheduler disabled. Three Windows menu cycles passed. A 20.21 s
sample after the last repack used 1790 ticks at 100 Hz (88.6% of one core).
This is not an Android display or APK import test.

For an opt-in A/B test, GZVM_IDLE_AP_MS=24 requests a longer sleep for
idle-hinted secondary CPUs only after all eight idle affinity changes
succeed. Range 12..24 ms, default and invalid values use 12 ms. CPU 0
and the active mapping keep 12 ms. A wake can still incur the remaining
sleep and the placement sampling interval. Check guest clocks, background
work and input latency before enabling this profile outside the lab.
