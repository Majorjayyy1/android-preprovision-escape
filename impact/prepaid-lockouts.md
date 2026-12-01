# Prepaid carrier setup lockouts

Prepaid carriers ship devices that refuse to continue unless a SIM from that
carrier is present. These lockouts can be bypassed from the pre-provisioned
state.

**Tested against:**

- **Cricket**: the "Your SIM card is not supported" lock screen
- **Verizon prepaid**
- **Metro** tablets: the "insert a SIM to continue" screen

## Steps

1. Enter through [Vector 1 (EMM QR)](../vectors/01-emm-qr.md) on a new or
   factory-reset device.
2. From Chrome, install a DPC and an activity launcher and complete setup from
   the pre-provisioned state, the same way as in
   [Carrier-lock persistence](carrier-lock.md).
3. The device reaches the home screen without the carrier lockout screen.

No root or ADB access is needed.

## Persistence

- **Reboots:** the bypass survives.
- **Factory reset:** the lockout returns, and the steps have to be repeated.

---

[← Back to overview](../README.md)
