This is my documentation for getting HDR to work

## Steam/Hero Proton

With Mangohud enabled - HDR
```
mangohud PROTON_ENABLE_WAYLAND=1 PROTON_ENABLE_HDR=1 %command%
```
Without Mangohud enabled - HDR
```
PROTON_ENABLE_WAYLAND=1 PROTON_ENABLE_HDR=1 %command%
```
NOTE: Be sure to run without HDR if first launch.
```
mangohud PROTON_ENABLE_WAYLAND=1 %command%
```
If that does not work (i.e. Battlenet launcher for first log in)
```
mangohud  %command%
```
Added a stub implementation for amdxc64.dll to enable FSR4 Use FSR4_UPGRADE=1 to upgrade FSR3.1 games to FSR4
```
FSR4_UPGRADE=1
```
## MPV

Option 1 - Sort of working
```
mpv --vo=gpu-next --target-colorspace-hint=yes --gpu-context=waylandvk
```

Option 2
```
mpv --vo=dmabuf-wayland --profile=high-quality --hwdec=yes --gpu-context=auto
```