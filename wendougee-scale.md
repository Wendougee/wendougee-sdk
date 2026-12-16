# Wendougee Scale Bluetooth Low Energy Protocol Specification

> **Languages:** **English** (normative reference) · [简体中文](./wendougee-scale.zh-CN.md)

**Supported models: DATA-S, LITA, SIGMA**

| Field | Value |
|---|---|
| Document identifier | WENDOUGEE-SCALE-BLE |
| Specification version | 2.2.0 |
| Status | Published |
| Publication date | 2026-12-16 |
| Supersedes | Version 2.1.0 (2026-12-16) |
| Supported models | DATA-S, LITA, SIGMA |
| Minimum app version | 3.3.0+ |
| License | MIT |

**Abstract.** This document specifies the Bluetooth Low Energy (BLE) interface of the Wendougee scale implemented on the DATA-S, LITA, and SIGMA machine models. It defines the advertising name convention, GATT service and characteristics, frame format and frame check sequence, command set, protocol behavior, and conformance requirements for host applications.

## Contents

- [1. Introduction](#1-introduction)
- [2. Bluetooth Low Energy interface](#2-bluetooth-low-energy-interface)
- [3. Frame format](#3-frame-format)
- [4. Command set](#4-command-set)
- [5. Protocol behavior](#5-protocol-behavior)
- [6. Security considerations](#6-security-considerations)
- [7. Conformance](#7-conformance)
- [8. References](#8-references)
- [Appendix A. Test vectors](#appendix-a-test-vectors)
- [Appendix B. Revision history](#appendix-b-revision-history)
- [Appendix C. Compatibility notes](#appendix-c-compatibility-notes)

## 1. Introduction

### 1.1 Scope

This specification defines the BLE GATT interface and application-layer protocol used between a Wendougee scale (the scale) and a host application (the host). It covers:

- the advertising name convention;
- the GATT service and characteristics;
- frame layout, byte order, and the frame check sequence (FCS);
- the command set exchanged over the interface;
- protocol behavior and conformance requirements.

Firmware update procedures, factory calibration, manufacturing test modes, and customer-specific protocols carried on the Reserved characteristic are outside the scope of this specification. Advertising timing, address type, transmit power, and security policy are implementation-defined except where this document states otherwise.

### 1.2 Conformance language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals, as shown here.

### 1.3 Terminology

| Term | Definition |
|---|---|
| Host | The BLE central and GATT client that writes commands to the scale and receives notifications from it. A mobile application, controller, or test tool is a host. |
| Scale | The Wendougee BLE peripheral and GATT server that implements this specification. |
| Octet | An 8-bit quantity. |
| Frame | The complete protocol data unit defined in Section 3: Header, Command ID, Length, Data, and FCS. |
| Command ID | The one-octet identifier of a frame type (Section 4). |
| Data | The command-specific payload of a frame. Its length is given by the Length field. |
| Notification | A GATT notification sent on the Notify characteristic. Each notification carries one frame. |
| Reserved | A field, value, or characteristic that is not defined by this specification. A conforming implementation MUST NOT use it unless this document states otherwise. |

### 1.4 License

Copyright © 2026 Wendougee. This specification is licensed under the MIT License. The full license text is in [LICENSE](./LICENSE).

### 1.5 Supported models, firmware, and app requirements

This is an open protocol published by Wendougee. It is currently supported on the following machine models. The listed firmware versions are required for this protocol revision.

The official Wendougee app MUST be version 3.3.0 or later. In addition to the latest release available in the app stores, a daily BETA app build is available for download.

| Model | Host firmware version | Bluetooth firmware version | Notes |
|---|---|---|---|
| DATA-S | 18713 | 208 | |
| LITA | 22439 | 325 | Firmware currently in beta. |
| SIGMA | 22439 | 325 | Open scale protocol currently in beta. |

**SIGMA beta access.** Contact an administrator and provide the device number to have the SIGMA open scale protocol enabled on the backend.

**Latest app-store release.** <https://app.wendougee.com/>

<a href="https://app.wendougee.com/"><img src="./assets/app-download-qr.png" alt="QR code for the latest Wendougee app release" width="180"></a>

**Daily BETA app build.** <https://dqr.cn/oeSKLn/qyAKX7B>

<a href="https://dqr.cn/oeSKLn/qyAKX7B"><img src="./assets/app-download-beta-qr.png" alt="QR code for the Wendougee daily BETA app build" width="180"></a>

The daily BETA build may be updated more frequently and may be less stable than the latest app-store release.

## 2. Bluetooth Low Energy interface

### 2.1 Advertising

| Item | Value |
|---|---|
| Complete Local Name | `<product identifier prefix>_<unique identifier>` |
| Advertised model number | `EC340-BT` |

The scale advertises a Complete Local Name in the form `<product identifier prefix>_<unique identifier>`. A single underscore (`_`) separates the two parts. For example, `wendougee_000001` and `wendougee_000002` are valid names.

The product identifier prefix identifies the product or integration. The unique identifier distinguishes the individual device. The unique identifier MUST be unique among devices that share the product identifier prefix. Two devices MUST NOT advertise the same Complete Local Name; each device MUST be assigned a unique name to avoid conflicts.

A Complete Local Name of this form MUST be between 6 and 30 characters inclusive. A host MUST accept any Complete Local Name of 6 to 30 characters that follows this naming convention and MUST NOT require the `wendougee` prefix. Hosts SHOULD identify the device by the Service UUID in Section 2.2 rather than by its advertised name.

The previous `wendougee-XXXX` naming convention is superseded and MUST NOT be used by new implementations.

**Product identifier prefix registration.** A device to be integrated MUST use an approved product identifier prefix. To register a prefix, join the [Wendougee official Discord community](https://discord.gg/2U6wna55H5) and contact an administrator. The prefix MUST be registered and approved before it is used in advertising. A host MUST NOT assume that all devices use the `wendougee` prefix.

`EC340-BT` is the model number reported by the scale and is distinct from the machine model names listed in Section 1.5.

Advertising interval, address type, and transmit power are implementation-defined and are not specified by this document.

### 2.2 GATT service and characteristics

The scale exposes the following primary service and characteristics. Attribute handles are assigned at run time and are not stable; hosts MUST identify the service and characteristics by UUID.

| Attribute | UUID | Properties | Direction | Description |
|---|---|---|---|---|
| Service | `E10355E4-C3F8-41FA-A5CF-C4B7CEE9A553` | Primary Service | — | Wendougee Scale Service. |
| Notify characteristic | `D34FA498-51AE-4541-89D7-1B4CBE708534` | Notify | Scale → Host | Delivers all scale-originated frames. |
| Write characteristic | `7CF726E0-ADE3-4AEB-9F6F-6C35999CEA72` | Write | Host → Scale | Accepts all host-originated commands. |
| Reserved characteristic | `2CAC5372-FFE4-4958-89F0-17B29A148366` | Read | — | Reserved for customer-specific protocols. Not defined by this specification. |

The host MUST enable notifications on the Notify characteristic before it can receive scale-originated frames. For a standard GATT notification, the host writes `0x0001` to the Client Characteristic Configuration Descriptor (CCCD, UUID `0x2902`) of the Notify characteristic.

All host-to-scale frames are sent as GATT writes to the Write characteristic. All scale-to-host frames are sent as GATT notifications on the Notify characteristic. The Reserved characteristic MUST NOT be used to carry any frame defined in this specification.

> **Erratum — Service UUID.** Versions 1.0.4 and earlier printed the Service UUID as `E10355E4-C3F8-41FA-54CF-C4B7CEE95453`. That value is incorrect. Implementations MUST use `E10355E4-C3F8-41FA-A5CF-C4B7CEE9A553`. A host that subscribes using the legacy value will not find the service.

### 2.3 Transaction model

Communication takes place after a BLE connection has been established and notifications on the Notify characteristic have been enabled. The host initiates all writes; the scale sends frames by notification.

Each GATT write or notification carries exactly one frame. A frame MUST NOT be split across multiple writes or notifications, and multiple frames MUST NOT be combined in a single write or notification. All frames defined in this revision are at most 12 octets long, so they fit within the 20-octet default ATT payload corresponding to an ATT_MTU of 23 octets. No fragmentation procedure is used.

The protocol defines no transaction identifier, sequence number, acknowledgment frame, error frame, or retransmission mechanism. A response defined in Section 4 confirms only the value it carries.

## 3. Frame format

### 3.1 Byte order and notation

Octets are transmitted in the order shown, from left to right. Hexadecimal octets are written as two digits; for example, `5A` is one octet. Multi-octet integer fields are transmitted in big-endian order (most significant octet first). Signed integers use two's-complement representation. Offsets are zero-based octet offsets.

| Type | Width | Meaning |
|---|---|---|
| `uint8` | 1 octet | Unsigned 8-bit integer. |
| `int16` | 2 octets | Signed, two's-complement 16-bit integer. |
| `int32` | 4 octets | Signed, two's-complement 32-bit integer. |
| `ASCII[n]` | n octets | Fixed-length ASCII text with no implied terminator. |

### 3.2 Frame layout

| Offset | Size (octets) | Field | Description |
|---|---|---|---|
| 0 | 1 | Header | Always `0x54`. |
| 1 | 1 | Command ID | Identifies the frame type (Section 4.1). |
| 2 | 1 | Length | Number of octets in Data, from 0 to 255. |
| 3 | Length | Data | Command-specific payload. Absent when Length is zero. |
| 3 + Length | 1 | FCS | Frame check sequence defined in Section 3.3. |

The total frame size is `4 + Length` octets. The Length field counts only the Data field; it does not include the Header, Command ID, Length field, or FCS. The field order and sizes are fixed. There is no padding, byte stuffing, or frame terminator.

### 3.3 Frame Check Sequence

The FCS is the bitwise exclusive OR (XOR) of all octets from the Command ID through the final octet of Data, inclusive. The Header and FCS octets are not included in the calculation:

```text
FCS = Command_ID XOR Length XOR Data[0] XOR ... XOR Data[Length - 1]
```

For example, the frame `54 03 01 46 44` has Header `0x54`, Command ID `0x03`, Length `0x01`, Data `0x46`, and `FCS = 0x03 XOR 0x01 XOR 0x46 = 0x44`.

The following C function implements the definition. It is illustrative; the formula above is normative.

```c
#include <stddef.h>
#include <stdint.h>

/*
 * Compute the FCS of a complete frame.
 * frame[0] = Header, frame[1] = Command ID, frame[2] = Length,
 * frame[3 .. 3 + Length - 1] = Data.
 * The returned value belongs in frame[3 + frame[2]].
 * The caller MUST ensure that the buffer contains a complete frame.
 */
uint8_t wendougee_fcs(const uint8_t *frame)
{
    uint8_t fcs = frame[1] ^ frame[2];
    for (size_t i = 0; i < frame[2]; ++i) {
        fcs ^= frame[3 + i];
    }
    return fcs;
}
```

The FCS is an error-detection code only. It is not a cryptographic checksum or message authentication code.

### 3.4 Frame validation

After receiving a complete GATT write or notification, a receiver MUST validate the frame as follows:

1. The frame is at least 4 octets long and its Header octet is `0x54`.
2. The total frame size equals `4 + Length`.
3. The Length value equals the value defined for the Command ID and direction in Section 4.
4. The received FCS equals the FCS computed as defined in Section 3.3.

A receiver MUST discard a frame that fails any of these checks and MUST NOT act on any field of that frame. A receiver MUST also discard a frame whose Command ID is unassigned or whose direction is not valid for the receiver's role. The protocol defines no error response; invalid frames are not answered.

## 4. Command set

### 4.1 Command summary

This specification uses the same Command ID space in both directions. For Commands `0x06`, `0x07`, and `0x08`, the host sends a set command and the scale returns a frame with the same Command ID and layout. Command IDs are not transaction identifiers.

| Command ID | Name | Direction | Data length (octets) | Data fields |
|---|---|---|---|---|
| `0x01` | Weight report | Scale → Host | 7 | weight, flow, unit |
| `0x02` | Unassigned | — | — | — |
| `0x03` | Battery level report | Scale → Host | 1 | battery |
| `0x04` | Version response | Scale → Host | 8 | version |
| `0x05` | Version request | Host → Scale | 0 | none |
| `0x06` | Operating mode set / report | Host → Scale; Scale → Host | 1 | mode |
| `0x07` | Weight unit set / report | Host → Scale; Scale → Host | 1 | unit |
| `0x08` | Machine ID set / report | Host → Scale; Scale → Host | 1 | machine_id |
| `0x09`–`0xFF` | Unassigned | — | — | — |

A host MUST NOT send Command IDs `0x01`, `0x03`, or `0x04`, and a scale MUST NOT send Command ID `0x05` or any unassigned Command ID. An unassigned Command ID or a reserved field value MUST be ignored by a receiver as specified in Section 5.3.

### 4.2 Weight report (Command ID `0x01`)

- **Direction:** Scale → Host
- **Data length:** 7 octets
- **Trigger:** Unsolicited notification. After notifications are enabled, the scale sends this report every 100 ms by default (Section 5.1).

Offsets in the following table are relative to the start of Data.

| Data offset | Size | Field | Type | Description |
|---|---|---|---|---|
| 0 | 4 | weight | `int32` | Weight, encoded as a signed scaled integer. |
| 4 | 2 | flow | `int16` | Weight flow, encoded as a signed scaled integer. |
| 6 | 1 | unit | `uint8` | Unit for both weight and flow: `0x00` = gram; `0x01` = ounce. Other values are reserved. |

The resolution (least significant bit value) depends on the unit:

| unit | Unit | Weight resolution | Flow resolution |
|---|---|---|---|
| `0x00` | gram (g) | 0.1 g per count | 0.1 g/s per count |
| `0x01` | ounce (oz) | 0.01 oz per count | 0.01 oz/s per count |
| `0x02`–`0xFF` | Reserved | — | — |

For example, a weight value of 1000 with `unit = 0x00` represents 100.0 g, while a weight value of 1000 with `unit = 0x01` represents 10.00 oz. The same unit applies to both `weight` and `flow`. Negative values are valid and are encoded in two's complement; for example, -1000 is `FF FF FC 18`.

The scale MUST include the current unit in every weight report. The host MUST interpret `weight` and `flow` using the unit carried in that same frame. A receiver MUST ignore a weight report whose `unit` field is reserved.

Examples:

| Description | Frame |
|---|---|
| +100.0 g, flow 0.0 g/s | `54 01 07 00 00 03 E8 00 00 00 ED` |
| -100.0 g, flow 0.0 g/s | `54 01 07 FF FF FC 18 00 00 00 E2` |
| +12.34 oz, flow 0.00 oz/s | `54 01 07 00 00 04 D2 00 00 01 D1` |

### 4.3 Battery level report (Command ID `0x03`)

- **Direction:** Scale → Host
- **Data length:** 1 octet
- **Trigger:** Unsolicited notification.

| Data offset | Size | Field | Type | Description |
|---|---|---|---|---|
| 0 | 1 | battery | `uint8` | Remaining battery level as a whole percentage, from 0 to 100 inclusive. |

The scale sends this notification to report its remaining battery capacity. Values from `0x65` to `0xFF` are invalid; a receiver MUST ignore a battery level report whose value is greater than 100.

Example (battery level 70%):

```text
54 03 01 46 44
```

### 4.4 Version (Command IDs `0x04` and `0x05`)

The host requests the firmware version with Command ID `0x05`. The scale returns the version with Command ID `0x04`.

**Version request**

- Direction: Host → Scale
- Command ID: `0x05`
- Data length: 0 octets

```text
54 05 00 05
```

**Version response**

- Direction: Scale → Host
- Command ID: `0x04`
- Data length: 8 octets

| Data offset | Size | Field | Type | Description |
|---|---|---|---|---|
| 0 | 8 | version | ASCII[8] | Eight ASCII characters identifying the firmware version. The string can include a customer-defined prefix. |

Example (version string `EC340-03`):

```text
54 04 08 45 43 33 34 30 2D 30 33 13
```

The version string is eight octets of ASCII data. It is not required to be null-terminated. Its content is assigned by Wendougee and/or the customer. A host SHOULD treat the string as opaque text for display and logging, and MUST NOT use it to infer protocol capabilities.

### 4.5 Operating mode (Command ID `0x06`)

- **Directions:** Host → Scale (set); Scale → Host (report)
- **Data length:** 1 octet
- **Layout:** Same in both directions.

| Data offset | Size | Field | Type | Description |
|---|---|---|---|---|
| 0 | 1 | mode | `uint8` | Operating mode value from the table below. |

| mode | Mode |
|---|---|
| `0x00` | Manual |
| `0x01` | Espresso |
| `0x02` | Pour-over |
| `0x03` | Bluetooth control |
| `0x04`–`0xFF` | Reserved |

The host writes a set frame containing a defined mode value. On receipt of a valid set frame, the scale MUST apply the requested mode and respond with a frame containing its current mode. The response uses Command ID `0x06`, Length 1, and the same one-octet layout. A host MUST NOT send a reserved mode value; a scale that receives one MUST ignore the frame.

The same frame format is used for setting the mode and for reporting the current mode:

| Mode | Example frame |
|---|---|
| Manual (`0x00`) | `54 06 01 00 07` |
| Espresso (`0x01`) | `54 06 01 01 06` |
| Pour-over (`0x02`) | `54 06 01 02 05` |
| Bluetooth control (`0x03`) | `54 06 01 03 04` |

### 4.6 Weight unit (Command ID `0x07`)

- **Directions:** Host → Scale (set); Scale → Host (report)
- **Data length:** 1 octet
- **Layout:** Same in both directions.

| Data offset | Size | Field | Type | Description |
|---|---|---|---|---|
| 0 | 1 | unit | `uint8` | `0x00` = gram (g); `0x01` = ounce (oz). Other values are reserved. |

The host writes a set frame containing a defined unit value. On receipt of a valid set frame, the scale MUST apply the unit and respond with its current unit using Command ID `0x07`, Length 1, and the same layout. The unit applies to the `weight` and `flow` fields of subsequent weight reports (`0x01`). A host MUST NOT send a reserved unit value; a scale that receives one MUST ignore the frame.

| Unit | Example frame |
|---|---|
| Gram (`0x00`) | `54 07 01 00 06` |
| Ounce (`0x01`) | `54 07 01 01 07` |

### 4.7 Machine ID (Command ID `0x08`)

- **Directions:** Host → Scale (set); Scale → Host (report)
- **Data length:** 1 octet
- **Layout:** Same in both directions.

| Data offset | Size | Field | Type | Description |
|---|---|---|---|---|
| 0 | 1 | machine_id | `uint8` | Host-assigned machine identifier. `0x00` is reserved. |

The host writes a set frame containing the machine identifier. The scale MUST respond with its current machine identifier using Command ID `0x08`, Length 1, and the same layout. A host SHOULD use a value from `0x01` to `0xFF`; `0x00` is reserved and MUST NOT be used.

Example (machine ID 1):

```text
54 08 01 01 08
```

## 5. Protocol behavior

### 5.1 Weight notification cadence

After a connection is established and notifications on the Notify characteristic are enabled, the scale sends a weight report (Command ID `0x01`) every 100 ms by default. This report is unsolicited and requires no request from the host. The interval is nominal and can vary with BLE connection scheduling. The host MUST NOT send a request to receive these reports.

### 5.2 Command responses

The version request (`0x05`) is answered by a version response (`0x04`). A valid set command (`0x06`, `0x07`, or `0x08`) is answered by a frame with the same Command ID that carries the scale's current value.

The protocol has no transaction identifier and no sequence number. A host SHOULD serialize set commands of the same type and treat the next matching frame as the response to the outstanding command. This specification defines no application-layer timeout or retry procedure; a host MAY implement its own.

### 5.3 Reserved values and extensibility

Unassigned Command IDs and reserved field values are reserved for future assignment by Wendougee. A host MUST NOT send an unassigned Command ID or a reserved field value. A receiver MUST ignore a frame containing an unassigned Command ID or a reserved field value and MUST NOT act on any field of that frame.

An implementation MUST NOT assign a meaning to a reserved value or an unassigned Command ID based on behavior observed in a particular firmware version. Future revisions of this specification may assign these values.

## 6. Security considerations

This protocol defines no application-layer authentication, authorization, encryption, replay protection, or key management. Link security depends on the BLE implementation, the GATT permissions of the scale, and the host operating system.

Wendougee RECOMMENDS that implementations use the Bluetooth LE security features supported by their platform, including LE Secure Connections and bonding where available. Deployment-specific security requirements are outside the scope of this specification.

The FCS is a simple XOR error-detection code (Section 3.3). It does not protect against intentional modification, replay, or spoofing and MUST NOT be used as a security check. Hosts SHOULD treat all received fields as untrusted input and validate their lengths and ranges before use.

## 7. Conformance

An implementation conforms to this specification if it implements the GATT interface in Section 2, the frame format and validation rules in Section 3, and the commands applicable to its role in Section 4, and satisfies the normative requirements of this document. Conformance does not require a host or scale to implement a command that is defined only for the other role.

A conforming scale MUST expose the service and characteristics listed in Section 2.2, MUST generate a valid FCS on every frame, and MUST follow the response and reporting behavior defined in Sections 4 and 5. A conforming host MUST discover the service and characteristics by UUID, MUST enable notifications as described in Section 2.2, MUST generate a valid FCS on every frame, and MUST validate every received frame as described in Section 3.4.

The examples in Appendix A can be used to check frame encoding and FCS calculation.

## 8. References

1. S. Bradner, "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997. <https://www.rfc-editor.org/rfc/rfc2119>
2. B. Leiba, "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, May 2017. <https://www.rfc-editor.org/rfc/rfc8174>
3. Bluetooth SIG, "Bluetooth Core Specification". <https://www.bluetooth.com/specifications/core-specification/>
4. Bluetooth SIG, "GATT Specification Supplement". <https://www.bluetooth.com/specifications/gatt/>
5. Bluetooth SIG, "Assigned Numbers". <https://www.bluetooth.com/specifications/assigned-numbers/>

## Appendix A. Test vectors

The frames in this appendix are informative examples for verification. They do not add requirements beyond the normative text.

| ID | Description | Frame |
|---|---|---|
| TV-01 | Version request | `54 05 00 05` |
| TV-02 | Version response, `EC340-03` | `54 04 08 45 43 33 34 30 2D 30 33 13` |
| TV-03 | Weight report: +100.0 g, 0.0 g/s, gram | `54 01 07 00 00 03 E8 00 00 00 ED` |
| TV-04 | Weight report: -100.0 g, 0.0 g/s, gram | `54 01 07 FF FF FC 18 00 00 00 E2` |
| TV-05 | Weight report: +12.34 oz, 0.00 oz/s, ounce | `54 01 07 00 00 04 D2 00 00 01 D1` |
| TV-06 | Battery level report: 0% | `54 03 01 00 02` |
| TV-07 | Battery level report: 70% | `54 03 01 46 44` |
| TV-08 | Battery level report: 100% | `54 03 01 64 66` |
| TV-09 | Set or report mode: manual | `54 06 01 00 07` |
| TV-10 | Set or report mode: espresso | `54 06 01 01 06` |
| TV-11 | Set or report mode: pour-over | `54 06 01 02 05` |
| TV-12 | Set or report mode: Bluetooth control | `54 06 01 03 04` |
| TV-13 | Set or report unit: gram | `54 07 01 00 06` |
| TV-14 | Set or report unit: ounce | `54 07 01 01 07` |
| TV-15 | Set or report machine ID: 1 | `54 08 01 01 08` |
| TV-16 | Set or report machine ID: 255 | `54 08 01 FF F6` |

## Appendix B. Revision history

| Version | Date | Changes |
|---|---|---|
| 1.0.1 | — | Initial Wendougee Bluetooth protocol. |
| 1.0.2 | 2026-07-18 | Added the mode value table for command `0x06`; added the host machine ID command `0x08`. |
| 1.0.3 | 2026-07-30 | Changed the advertised Local Name convention. |
| 1.0.4 | 2026-07-30 | Clarified the weight and flow resolution for grams and ounces in command `0x01`. |
| 1.0.5 | 2026-11-09 | Corrected the Service UUID from `…41FA-54CF-C4B7CEE95453` to `…41FA-A5CF-C4B7CEE9A553`; corrected the missing heading for command `0x06`; removed a duplicate line for command `0x08`; completed the example frames. Command semantics are unchanged from 1.0.4. |
| 1.1.0 | 2026-12-16 | Full English revision for public release. Restructured the document as a normative specification, added conformance language, byte-order and frame-validation rules, security considerations, test vectors, and expanded metadata. The wire format and command semantics are unchanged from 1.0.5. |
| 1.2.0 | 2026-12-16 | Added the supported models and required firmware versions for DATA-S, LITA, and SIGMA; marked LITA firmware as beta; generalized the product description from EC340-BT to the supported machine models. The wire format and command semantics are unchanged from 1.1.0. |
| 1.3.0 | 2026-12-16 | Added the minimum app version requirement (3.3.0+). The wire format and command semantics are unchanged from 1.2.0. |
| 1.3.1 | 2026-12-16 | Clarified that the app version requirement applies to the official Wendougee app; added the official app download link and QR code. The wire format and command semantics are unchanged from 1.3.0. |
| 2.0.0 | 2026-12-16 | Changed the advertising name convention to `<product identifier prefix>_<unique identifier>` and required a unique name for each device. Added the official Discord community and product identifier prefix registration process. The frame format and command semantics are unchanged from 1.3.1. |
| 2.1.0 | 2026-12-16 | Marked SIGMA open scale protocol support as beta and documented that an administrator can enable it on the backend after the device number is provided. The frame format and command semantics are unchanged from 2.0.0. |
| 2.2.0 | 2026-12-16 | Documented the daily BETA app build alongside the latest app-store release and added its download link and QR code. The wire format and command semantics are unchanged from 2.1.0. |

## Appendix C. Compatibility notes

This appendix is informative. It describes known behavior of earlier implementations and items that are not standardized by this revision. It does not add protocol requirements.

1. **Undefined tare/zero command.** Some earlier host firmware sends `54 03 00 03` (Command ID `0x03`, Length 0) as a tare or zero request. This use is not defined by this specification. Command ID `0x03` is the Battery level report and requires Length 1; Length 0 is invalid for Command ID `0x03`. Support for a tare or zero command on the scale is unconfirmed, so the command is not part of this revision. Implementations MUST NOT rely on this behavior.
2. **FCS validation in legacy host firmware.** Some earlier host firmware checks only the Header and Command ID and does not validate the received FCS. Such firmware does not meet the validation requirements of Section 3.4. A scale implementation must still emit a correct FCS on every frame.
3. **Gram-only host behavior.** Some existing host implementations operate in grams only. If such a host receives a weight report with `unit = 0x01` (ounce), it sends `54 07 01 00 06` (Command ID `0x07`, Length 1, unit `0x00`) to request grams. This is host-side behavior, not a protocol requirement; conforming hosts can operate in either defined unit.
