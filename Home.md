# Marlin 1.1.8 TEVO Tornado custom version WiKi

Available at [Marlin_Tornado_Wiki] (https://github.com/agnunez/Marlin_Tornado)

This is an updated Marlin 1.1.8 version customized for TEVO Tornado 3D Printer.

##ChangeLog

20180312 version [@agnunez](https://github.com/agnunez/)
 - Change Filament Sensor pin assignment to Z+ connector (pin 19) to release Servo Connector for BLTouch
 - Change PARK position to X_MIN+10, Y_MIN+10, 0 to avoid Z axis backlog causing missing layers (single Z axis)
 - Enable Filament Sensor with false inversion switch (1=No filament, 0=Filament ok).
 - Create a branch from orginal Marlin 1.1.8 to version control of Tornado customizations
 
