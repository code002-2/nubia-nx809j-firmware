# nubia-nx809j-firmware

Firmware blobs extracted from the **Nubia Red Magic 11S Pro+ (NX809J)**,
SoC Qualcomm SM8850 (kaanapali), for mainline Linux bring-up.

> ⚠️ **Proprietary / redistribution-restricted.** Qualcomm / ZTE proprietary
> binary firmware, extracted for personal bring-up. NOT GPL. Keep this repo
> private.

## Layout (mirrors the Android /vendor tree, sheng-firmware-style)

```
qcom/                                 GPU firmware (Adreno 840)
  gen80200_gmu.bin / gen80200_sqe.fw / gen80200_aqe.fw / gen80200_zap.mbn
  gen80000_* / gen80900_*             alternate GPU variants
qcom/sm8850/nx809j/                   remoteproc + PIL firmware (split .mdt + .bXX)
  adsp.mdt + adsp.b00..b40            ADSP (+ adsp_dtb.mdt)
  cdsp.mdt + cdsp.bXX                 CDSP (+ cdsp_dtb.mdt)
  modem.mdt + modem.bXX               Modem/MPSS (+ modem_dtb.mdt)
  ipa_fws.* / fw_ipa_gsi_5.5_p.elf    IPA
  hdcp1 / hdcp2p2 / hdcpsrm          HDCP
  goodixfp64 / fingerpr              fingerprint
  featenabler / evautil64 / soter64 / ops / smplap* / sp_license / ifaa
  05B04A44-… / 32552B22-… / FD719D50-…   GUID-named PIL sets
  kaanapali/qdsp6m.qdb               QDSP6 modem DB
  peach/                             WCN7850 (peach) WiFi board data (raw; needs ath12k layout conversion)
  modem_oem/ modem_pr/               modem OEM/PR
qca/                                 Bluetooth (brhbtfw20.tlv, brhbtnv20.*)
firmware/rfsa/{adsp,cdsp,sdsp}/      DSP audio shared libs (.so) from /vendor/dsp
firmware/                            peripheral firmware from /vendor/firmware
  aw882xx_acf.bin / aw9620x_* / aw22xxx_fw.bin   Awinic smartpa / SAR / RGB LED
  aw_cfg*                            Awinic configs
  CAMERA_ICP.* / CAMERA_ICP_1.*      camera ICP
  evass.* / vpu33..vpu40             EVA / VPU
  nubia_all_rgb_{red,green,blue}.bin RGB LED patterns
  st54l_fw*.bin                      ST54L secure element (NFC/Felica)
  fan_led_{on,off}.bin               fan LED
  haptic_ram.bin / lamps_init.bin / micop_ram.bin / ois_dw9785* / syna_firmware.img / tiktap* / touch_led_*
```

## Mainline usage

- **GPU**: copy `qcom/gen80200_{gmu.bin,sqe.fw,aqe.fw}` to `/lib/firmware/`
  (names match the in-tree a840 catalog exactly) and the Adreno 840 binds.
- **remoteprocs**: vendor provides split PIL (`.mdt` + `.bXX`). The
  kaanapali-mtp.dts `firmware-name` is `qcom/kaanapali/<x>.mbn` (single);
  either drop the `.mbn` suffix so `qcom_mdt_load` loads the split set, or
  repack into a single `.mbn`. Copy the set to `/lib/firmware/qcom/sm8850/nx809j/`.
- **WiFi**: `qcom/sm8850/nx809j/peach/` holds raw WCN7850 board data
  (bdwlan.e**, amss20.bin). ath12k wants `ath12k/WCN7850/hw2.0/{amss.bin,
  board-2.bin, m3.bin}` — needs conversion (combine bdwlan.e** into board-2.bin,
  rename amss20.bin -> amss.bin).

## Source

Extracted via adb (root, KernelSU) from stock `REDMAGIC/NX809J
BQ2A.250705.001-BP2A.250605.031.A3` (kernel 6.12.23):
```
adb shell su -c "cd /vendor && tar cf /data/local/tmp/vendor-firmware.tar firmware firmware_mnt bt_firmware dsp"
adb pull /data/local/tmp/vendor-firmware.tar
```
