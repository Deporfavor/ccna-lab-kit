# Lab 5 · Mock exam 1 (covers Labs 1-4)

| | |
|---|---|
| **CCNA 200-301 v1.1 topics** | 1.1, 1.6, 1.7, 1.13, 2.1, 2.2 |
| **Time** | 2 hours: **Section A** theory (45 min) + **Section B** practical (75 min) |
| **Marks** | Section A: 20 (answer with `labctl exam 5`) · Section B: 10 (marked automatically by `labctl check 5`) |
| **Rules** | Closed book: no lab sheets, notes or other people. You *may* use `?` and the device help. |

```bash
labctl hello 5
labctl start-lab 5
labctl exam 5            # Section A (theory)
```

Section A is answered with `labctl exam 5`. Section B notes go in `my-work/answers/lab05.md`.

---

## Section A · Theory (20 marks, 1 mark each, 45 minutes)

20 scenario questions, all multiple choice. You answer them **inside the codespace**, one question at a time:

```bash
labctl exam 5
```

![What the exam screen looks like](img/exam-screen.svg)

| To... | Type |
|---|---|
| answer | `a`, `b`, `c` or `d`, then Enter. It is saved at once and the next question appears |
| move | Enter = next · `p` = previous · a number (e.g. `12`) = go to that question |
| change an answer | go back to the question and type another letter (`x` clears it) |
| mark a question to come back to | `f` (flag) |
| see all your answers | `r` (review) |
| hand in | `s`, then type `SUBMIT` |
| take a break / leave | `q` saves everything. Run `labctl exam 5` again to carry on |

- **Nothing is lost.** Every answer is saved the moment you type it, even if the codespace disconnects.
- **No marks are taken off** for wrong answers, so answer every question. The review screen shows any you skipped.
- **Your options are shuffled.** Your neighbour's "B" isn't your "B", so don't compare.
- After `SUBMIT` your answers are uploaded and locked. `labctl exam 5 --receipt` shows what you handed in.
- Your lecturer has the answer key; it's not in this kit.

Then do Section B in the same codespace (`labctl start-lab 5` if you haven't yet).

---

## Section B · Practical: fix the Faculty network (10 marks)

![Lab 5 topology](img/lab05-topology.svg)

**The design (this is correct, and you must not change it):**

| Device | Port / interface | Should be |
|---|---|---|
| SW1, SW2 | VLANs | 10 STAFF, 20 STUDENTS, 99 NATIVE |
| SW1 | e1 / e2 / e7 | access VLAN 10 / access VLAN 20 / access VLAN 10 (to R1) |
| SW2 | e1 / e2 | access VLAN 10 / access VLAN 20 |
| SW1 ↔ SW2 | e8 | trunk, native 99, allowed 10,20,99 |
| PC1, PC3 | e0 | 10.10.10.11/24 and 10.10.10.13/24, gateway 10.10.10.1 |
| PC2, PC4 | e0 | 10.20.20.12/24 and 10.20.20.14/24 (students have no gateway) |
| R1 | e0 / e1 | 10.10.10.1/24 / 172.16.0.1/24 |
| SRV | e0 | 172.16.0.10/24, gateway 172.16.0.1, web page on port 80 |

**The help-desk tickets:**

1. *"The two student PCs (PC2 and PC4) can't reach each other."*
2. *"Staff can't open the file server at http://172.16.0.10."*
3. *"PC3 in the staff room can't reach anything at all."*

There are **five faults** in total. Each is worth 2 marks. Find them with `show` commands, `ping` and `ip addr` / `ip route` before you change anything. That's how you'd work on a live network.

Useful checks: `net PC1 curl -s http://172.16.0.10` · `net SW1 show vlan brief` · `net SW2 show interfaces trunk` · `net R1 show interface brief` · `net PC3 ip addr` · `net SRV ip route`

In `my-work/answers/lab05.md`, under **Practical notes**, write one line per fault: *where it was, how you found it, the command that fixed it.*

```bash
labctl check 5      # as often as you like
labctl submit 5     # before the time is up
```
