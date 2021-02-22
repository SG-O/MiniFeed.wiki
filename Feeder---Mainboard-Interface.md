# Feeder - Mainboard Interface

Protocol version: 0x01 (Prerelease)


## Addressing

Up to 64 Feeders can be addressed on the same bus. The Feeder in the first slot (Feeder 0) has the 7bit I2C address 0x10. Feeder 63 has address 0x4F. Address 0x56 is used by the feeder in Bootloader mode.

The Feeder detects in which slot it's plugged in by measuring the voltage applied to the ID Pin. 

`N`: Feeder slot number (0 - 63)


```
VID = (N+1) × 47mV ±23.5mV
```



## Controller write


### Data transfer


#### Short opcode


<table>
  <tr>
   <td>S
   </td>
   <td>Address W
   </td>
   <td>Ack
   </td>
   <td>Opcode
   </td>
   <td>Ack
   </td>
   <td>CRC8
   </td>
   <td>Ack
   </td>
   <td>S
   </td>
   <td>Address R
   </td>
   <td>Ack
   </td>
   <td>Error
   </td>
   <td>NAck
   </td>
   <td>P
   </td>
  </tr>
</table>


Opcode 128 - 253

Opcode 255: Reserved. Do not use

Total length: 5 bytes


#### Long opcode


<table>
  <tr>
   <td>S
   </td>
   <td>Address W
   </td>
   <td>Ack
   </td>
   <td>Length
   </td>
   <td>Ack
   </td>
   <td>Opcode
   </td>
   <td>Ack
   </td>
   <td>N

<table>
  <tr>
   <td>Data
   </td>
   <td>Ack
   </td>
  </tr>
</table>


   </td>
   <td>CRC16_H

   </td>
   <td>Ack

   </td>
   <td>CRC16_L

   </td>
   <td>Ack

   </td>
   <td>...

   </td>
  </tr>
</table>



<table>
  <tr>
   <td>...
   </td>
   <td>S
   </td>
   <td>Address R
   </td>
   <td>Ack
   </td>
   <td>Error
   </td>
   <td>NAck
   </td>
   <td>P
   </td>
  </tr>
</table>


Length 0-127: Data length

Opcode 0 - 125

Opcode 126 - 127: Reserved. Do not use

Total length: Data length + 7 bytes


### CRC

The CRC used is CRC-32 (0x04C11DB7) with only the lower n Bits used after the final round.


#### CRC-8

7bit address left shifted + Opcode


#### CRC-16

7bit address left shifted + Opcode + N[Data]

Append 0x00 if needed.


## Controller read


### Data transfer


#### Short read


<table>
  <tr>
   <td>S
   </td>
   <td>Address W
   </td>
   <td>Ack
   </td>
   <td>0xFD
   </td>
   <td>Ack
   </td>
   <td>Value
   </td>
   <td>Ack
   </td>
   <td>S
   </td>
   <td>Address R
   </td>
   <td>Ack
   </td>
   <td>Data
   </td>
   <td>Ack
   </td>
   <td>CRC8
   </td>
   <td>NAck
   </td>
   <td>P
   </td>
  </tr>
</table>


Value 128 - 254: Select data to read

Value 255: Reserved. Do not use it

Total length: 6 bytes


#### Long read


<table>
  <tr>
   <td>S
   </td>
   <td>Address W
   </td>
   <td>Ack
   </td>
   <td>0xFE
   </td>
   <td>Ack
   </td>
   <td>Value
   </td>
   <td>Ack
   </td>
   <td>...
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>...
   </td>
   <td>S
   </td>
   <td>Address R
   </td>
   <td>Ack
   </td>
   <td>Length
   </td>
   <td>Ack
   </td>
   <td>N

<table>
  <tr>
   <td>Data
   </td>
   <td>Ack
   </td>
  </tr>
</table>


   </td>
   <td>CRC16_H

   </td>
   <td>Ack

   </td>
   <td>CRC16_L

   </td>
   <td>NAck

   </td>
   <td>P

   </td>
  </tr>
</table>


Value 0 - 126: Select data to read

Value 127: Reserved. Do not use it

Length 0-127: Length of data to expect

Total length: Data length + 7 bytes


### 


### CRC

The CRC used is CRC-32 (0x04C11DB7) with only the lower n Bits used after the final round.


#### CRC-8

7bit address left shifted + 0xFD + Value + Data


#### CRC-16

7bit address left shifted + 0xFE + Value + N[Data]

Append 0x00 if needed.


## Error handling

At any time during Controller writes the Peripheral may NAck. This can indicate the following:

After Address: 



*   Peripheral not present
*   Peripheral not responding
*   Peripheral removed

After Length, Opcode, any Data byte or CRC16_H:



*   Peripheral not responding
*   Peripheral removed

After CRC16_L or CRC8:



*   Peripheral not responding
*   Peripheral removed
*   Command could not be executed. (Busy or Error)
*   CRC check fault


#### How to recover

After Address, Length, Opcode, any Data byte or CRC16_H:



1. Check Peripheral presence
2. If present: Resend and increment resend counter
3. If not present or resend counter over threshold: Store error and end transaction

After CRC16_H or CRC8:



1. Check Status
2. If Status "Ready" Resend and increment resend counter
3. If resend counter over threshold: Store error and end transaction

If the Controller reads more bytes than available from the Peripheral the Peripheral should send 0.

## Opcodes


### Long

0: Remaining parts (int32)

1: Total parts (int32)

2: Part pitch (uint8 in mm > 0)

3: Feed speed (uint8 > 0)

4: Low parts warning threshold (uint16)

5: Short part ID (5 chars + 0x00)

6: Long part ID (&lt;128 chars)

7: Display brightness (uint8 > 0)

8: Motor direction (uint8 0/1)

9: Motor slowdown delay (uint16 in ms)

10 - 124: Reserved. Do not use

125: Special. Do not use

126 - 127: Reserved. Do not use


### Short

128: NOP

129: Feed

130: Reset Error

131: Force error

132: Self Test

133 - 249: Reserved. Do not use

250: Initialize EEPROM

251: Enter Bootloader

252: Reset

253: Read Short

254: Read Long

255: Reserved. Do not use


## Values


### Long read

0: Feeder ID (3x uint32)

1: Firmware Version (uint64)

2: Hardware Version (uint64)

3: Remaining parts (int32)

4: Total parts (int32)

5: Low parts warning threshold (uint16)

6: Short part ID (5 chars + 0x00)

7: Long part ID (&lt;128 chars)

8: Motor slowdown delay (uint16 in ms)

9 - 124: Reserved. Do not use

125: Total feeds (uint64)

126: Special. Do not use

127: Reserved. Do not use


### Short read

128: Protocol version (uint8)

129: Status (uint8)

130: Error (uint8)

131: Part pitch (uint8 in mm)

132: Feed speed (uint8)

133: Display brightness (uint8)

134: Motor direction (uint8)

135-254: Reserved. Do not use

255: Reserved. Do not use


## Codes


### Status

0: Error

1: Ready

2: Busy

3-253: Reserved. Do not use

254: Unknown

255: Reserved. Do not use


### Error

0: No error

1: Unknown error

2: Motor stall

3: Configuration error

4: Out of components

5: No tape

6: Hardware failure

7: Power failure

8: WDT reset

9: Initialisation failure

10: Invalid input

11: Unknown method call

12: User caused

13: CRC error

14: Not executed, Busy

15: Feeder - Do not use, Mainboard - No feeder

16: Storage initialisation error

17: Invalid storage header

18: Storage write error

19: Too many config writes

20: Too many counter writes

21-127: Reserved. Do not use

128-143: Codes for debugging. Not used in release builds.

144-253: Reserved. Do not use

254: Unknown

255: Reserved. Do not use
