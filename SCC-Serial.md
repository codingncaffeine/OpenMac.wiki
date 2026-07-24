# SCC (Serial)

The Zilog Z8530 SCC is modeled only as far as booting to the Finder desktop requires — a safe, minimal stub rather than a working serial port. Real serial I/O is explicitly future work; this page documents the current stub's exact behavior.

## Register Access

Each port's control and data registers are split by address bit 2 (`addr & 0x4`): control at the base and base+2, data at base+4 and base+6. Control access uses the SCC's real register-pointer convention — the first write selects a register, and the *next* control write is the actual register data:

```cpp
if ((addr & 0x4) == 0) {                    // control access
    if (sccPtr_ == 0) {
        sccPtr_ = value & 0x0F;
        if ((value & 0xF0) != 0) sccPtr_ = value & 0x0F;  // commands fold in
    } else {
        sccRegs_[sccPtr_] = value;
        sccPtr_ = 0;
    }
}
```

Writes whose top nibble is non-zero (SCC command bytes, which combine a register select with a command in the same byte) are folded into a fresh register-select rather than treated as the second half of a pending pointer+data write — otherwise a command byte arriving mid-sequence would leave the tiny state machine stuck expecting a data byte that was never coming.

## Reads

Only two read registers are modeled, and only with fixed values:

| Register | Value | Meaning |
|---|---|---|
| RR0 | `0x04` | Transmit buffer empty |
| RR1 | `0x01` | All sent |
| anything else | `0` | (logged as `SCCd` in the access log) |

That's enough for the ROM's boot-time serial-port presence checks to succeed without hanging. No actual byte ever moves over a modeled serial line.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
