## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name: Hasini P** | | **Reg. No.: 26018235** | |
|---|---|---|---|
| **Date:02/12/2026** | | **Batch / Section: 26ODJ084** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="1600" height="833" alt="ex3d1" src="https://github.com/user-attachments/assets/f2cce3ea-8f50-4fe1-a7fe-7049bf4a0f98" />

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

<img width="1600" height="973" alt="ex3t1" src="https://github.com/user-attachments/assets/14e4820e-d986-4592-b8de-d1b527c0ee59" />

## B. CROSS CONNECTION

### Circuit diagram

<img width="1600" height="787" alt="ex3d2" src="https://github.com/user-attachments/assets/37cc892f-089f-41c5-88e4-99f3bb09a95e" />

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1600" height="1391" alt="ex3t2" src="https://github.com/user-attachments/assets/66542e17-d523-4c76-a854-f57a6c97f5b7" />

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1092" height="663" alt="ex3d3" src="https://github.com/user-attachments/assets/997f3ab4-387f-4c68-b877-0e92a0ebb77d" />

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="1236" height="787" alt="ex3d4" src="https://github.com/user-attachments/assets/61ad51dd-f483-49b5-a553-0ab8734cdaa5" />

**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
