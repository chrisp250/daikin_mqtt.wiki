# Daikin API - fw 2.8.0

## Common registers
```
OP: Control (2: Reference system, 3: Control system)
e_A002: p_01: Operation state after operation (00: Stop state, 01: Operation state)
e_3003: p_2D: Control content (00: Start of operation, 01: Stop, 02: Change setting)
e_3001: p_01: Operation mode (0000: fan, 0100: heating, 0200: cooling, 0300: automatic, 0500: dehumidifier)
```

## Fan mode
```
p_24: Wind improvement of the blower (000000: OFF, 0F0000: Swing, 140000: Circulation ON (wind improvement OFF), 010000: 1st stage (top), 020000: 2nd stage, 030000: 3rd stage, 040000: 4th stage, 050000: 5th stage, 060000: 6th stage (bom)
p_25: Wind direction of the blower left and right (000000: OFF, 0F0000: swing)
p_28: Air volume (0A00: Automatic, 0B00: Quiet, 0300: Air volume 1, 0400: Air volume 2, 0500: Air volume 3, 0600: Air volume 4, 0700: Air volume 5)
```

## Heating mode
```
p_03: Heating set temperature 32 = 25deg (0x32->50 -> 50/2 -> 25(deg))
p_07: Heating wind improvement (000000: OFF, 100000: automatic, 0F0000: swing, 140000: circulation ON (wind improvement OFF), 010000: 1st stage (top), 020000: 2nd stage, 0 30000: 3rd stage, 040000: 4th stage, 050000: 5th stage, 060000: 6th stage (bom)
p_08: Heating wind direction left and right (000000: OFF, 0F0000: swing)
p_0A: Heating air volume (0A00: automatic, 0B00: quiet, 0300: air volume 1, 0400: air volume 2, 0500: air volume 3, 0600: air volume 4, 0700: air volume 5)
```

## Cooling mode
```
p_02: Setting temperature of air conditioning 3A = 29deg (0x3A -> 58 -> 58/2 -> 29(deg))
p_03: Heating set temperature (0x32 -> 50 -> 50/2 -> 25(deg))
p_05: Under the wind improvement of air conditioning (000000: OFF, 100000: automatic, 0F0000: swing, 140000: circulation ON (wind improvement OFF), 010000: 1st stage (top), 020000: 2nd stage, 0 30000: 3rd stage, 040000: 4th stage, 050000: 5th stage, 060000: 6th stage (bom)
p_06: Air conditioning wind direction left and right (000000: OFF, 0F0000: swing)
p_09: Air volume of air conditioning (0A00: automatic, 0B00: quiet, 0300: air volume 1, 0400: air volume 2, 0500: air volume 3, 0600: air volume 4, 0700: air volume 5)
# The following two registers are not supported by smaller units
p_0B: Air conditioning humidity (when p_0C is 01) (00:OFF, 0A:50%, 0B:55%, 0C:60%)
p_0C: Humidity of air conditioning (00: OFF, 06: continuous, 01: ON (p_0B required))
```

## Automatic mode
```
p_1F: Automatic setting temperature (00:+-0, 01:+0.5 to 0A:+5, FF:-0.5 to F6:-5(deg))
p_20: Automatic wind improvement (000000: OFF, 100000: automatic, 0F0000: swing, 140000: circulation ON (wind improvement OFF), 010000: 1st stage (top), 020000: 2nd stage, 0 30000: 3rd stage, 040000: 4th stage, 050000: 5th stage, 060000: 6th stage (bom)
p_21: Automatic wind direction left and right (000000: OFF, 0F0000: swing)
p_26: Automatic air volume (0A00: Automatic, 0B00: Quiet, 0300: Air volume 1, 0400: Air volume 2, 0500: Air volume 3, 0600: Air volume 4, 0700: Air volume 5)
```

## Dehumidifier mode
```
p_22: Dehumidifying wind improvement (000000: OFF, 100000: automatic, 0F0000: swing, 140000: Circulation ON (wind improvement OFF), 010000: 1st stage (top), 020000: 2nd stage, 0 30000: 3rd stage, 040000: 4th stage, 050000: 5th stage, 060000: 6th stage (bom)
p_23: Automatic wind direction left and right (000000: OFF, 0F0000: swing)
p_27: Automatic air volume (0A00: Automatic, 0B00: Quiet, 0300: Air volume 1, 0400: Air volume 2, 0500: Air volume 3, 0600: Air volume 4, 0700: Air volume 5)
p_30: Dehumidifying humidity (if p_31 is 01) (00:OFF, 0A:50%, 0B:55%, 0C:60%)
p_31: Humidity of dehumidification (00: OFF, 06: continuous, 01: ON (p_30 required))
```

If anyone has the detail about other register, and how to interpret the data, please let me know and I'll add them here.