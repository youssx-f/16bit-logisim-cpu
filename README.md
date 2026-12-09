# 16-Bit Custom CPU in Logisim

16-bit single-bus processor built and simulated in **Logisim** for GUC Computer Organization and System Programming (CSEN 402). It pairs a 256x16 RAM, 6 registers on an 8-to-1 common bus, a 7-operation ALU, and a hardwired RTL control unit running a custom 7-instruction assembly set (`LDA`, `STA`, `ISZ`, `BUN`, `ADD`, `DIV`, `XOR`).

## Files

- `circuits/datapath_milestone1.circ`: Datapath circuit (256x16 RAM, 6 registers: `AR`, `PC`, `DR`, `AC`, `IR`, `TR`, 8-to-1 common bus, and 7-op ALU: `Transfer`, `ADD`, `SUB`, `MUL`, `DIV`, `COMP`, `XOR`).
- `circuits/cpu_complete.circ`: Complete CPU adding the hardwired RTL control unit, instruction decoder, and sequence counter.
- `program/program_rom.hex`: Machine-code ROM image for testing instructions in RAM.

## RTL Timing Cycles

### Fetch & Decode
- `T0`: `AR <- PC`
- `T1`: `IR <- M[AR], PC <- PC + 1`
- `T2`: `AR <- IR[11:4]`

### Execute (`D0..D6`)
- `LDA` (`D0`): `T3: DR <- M[AR]` | `T4: AC <- DR, SC <- 0`
- `STA` (`D1`): `T3: M[AR] <- AC, SC <- 0`
- `ISZ` (`D2`): `T3: DR <- M[AR]` | `T4: DR <- DR + 1` | `T5: M[AR] <- DR, if (DR = 0) then PC <- PC + 1, SC <- 0`
- `BUN` (`D3`): `T3: PC <- AR, SC <- 0`
- `ADD` (`D4`): `T3: DR <- M[AR]` | `T4: AC <- AC + DR, SC <- 0`
- `DIV` (`D5`): `T3: DR <- M[AR]` | `T4: AC <- AC / DR, SC <- 0`
- `XOR` (`D6`): `T3: DR <- M[AR]` | `T4: AC <- AC XOR DR, SC <- 0`

## Hardwired Control Equations

- **Register Load:** `LD_AR = T0 + T2`, `LD_IR = T1`, `LD_DR = T3*(D0+D2+D4+D5+D6)`, `LD_AC = T4*(D0+D4+D5+D6)`, `LD_PC = T3*D3`, `LD_TR = 0`
- **Increment & Clear:** `INC_PC = DR_Zero*D2*T6 + T1`, `INC_DR = D2*T4`, `CLR_SC = D2*T5 + (D0+D4+D5+D6)*T4 + (D1+D3)*T3`
- **Memory, ALU (`C2..C0`), & Bus (`S2..S0`):**
  - `READ = (D0+D2+D4+D5+D6)*T3 + T1`, `WRITE = D1*T3 + D2*T5`
  - `C2 = (D5+D6)*T4`, `C1 = (D4+D6)*T4`, `C0 = (D0+D5+D6)*T4`
  - `S2 = D1*T3 + D2*T5 + T2`, `S1 = D3*T3 + T0 + T2`, `S0 = (D0+D1+D2+D4+D5+D6)*T3 + T0 + T1`

## How to Run

1. Open `circuits/cpu_complete.circ` (or `circuits/datapath_milestone1.circ`) in **Logisim**.
2. Right-click the RAM block, choose **Load Image...**, and select `program/program_rom.hex`.
3. Enable clock ticks (**Simulate -> Ticks Enabled**) to step through execution.