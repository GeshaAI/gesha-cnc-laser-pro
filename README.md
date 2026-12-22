# GESHA CNC LASER PRO

**Android GRBL controller and G-code workspace · v1.0.4 FOCUS**

![Manual control screenshot (v1.0.3)](screenshot-1.png)

A Russian-language Android application developed for an ACMER P2 laser engraver and a GRBL-compatible CNC workflow. Designed for tablets, with an offline workspace.

## Downloads

- [Android APK – v1.0.4 FOCUS](GESHA_CNC_LASER_PRO_1.0.4_FOCUS.apk)
- [Source package, build instructions and test documentation](GESHA_CNC_LASER_PRO_1.0.4_SOURCE.zip)
- [SHA-256 checksums](SHA256SUMS.txt)

Android 13 or later. USB-OTG is the primary tested connection; compatible Wi-Fi/TCP controllers require independent testing.

## Features
- GRBL connection and status console, USB serial and Wi-Fi/TCP options.
- Manual X/Y jog and separate CNC mode, machine and work coordinates.
- G-code preview, import, editing and job controls.
- Image and vector project tools, material profiles and trajectory generation.
- Air Assist controls for compatible ACMER equipment.
- FOCUS preview feature (experimental; physical laser output has not been validated).

![Machine limit dialog screenshot (v1.0.1)](screenshot-2.png)

Screenshots show earlier builds of the actual application.

## Experimental release — safety first

**This is not a certified machine controller. Do not rely on the app as a safety interlock.** The configuration contains machine-specific default limits which may not match your equipment, including other ACMER P2 units. Verify your machine's limits, coordinate system and hardware safety mechanisms before any movement. Do not operate the laser unattended. Keep the beam disabled during initial testing, and verify paths with the laser off. Use the manufacturer's enclosure and appropriate protective equipment. Maintain access to hardware emergency stop and power isolation. Software pause or stop cannot guarantee shutdown after communication loss.

The earlier build report records 82 automated checks and signature verification for the FOCUS version. The original owner confirmed USB communication and manual motion on earlier versions. This release's physical focus pulse and universal machine compatibility have not been independently verified. Do not use the focus feature until validated safely by a qualified operator.

## Русский

Приложение для управления GRBL-станками с Android-планшета: USB-OTG, ручное управление, рабочий ноль, предпросмотр G-кода, обдув. Исходный архив содержит руководство, сборку и отчёты. Это экспериментальная версия: перед использованием проверьте машинные пределы и аварийную остановку, выполните контрольный проход без лазера. Не оставляйте включённый лазер без присмотра.

## Attribution
The bundled usb-serial-for-android library is distributed under its MIT license; see the source archive. No separate public reuse license for the original application has been declared. Independent project, not affiliated with ACMER.

If this project is useful, consider giving it a ⭐ on GitHub. Bug reports and compatibility feedback are welcome.
