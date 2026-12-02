# Lab 10 · Mock exam 2 (covers Labs 6-9)

| | |
|---|---|
| **CCNA 200-301 v1.1 topics** | 2.2, 3.1, 3.2, 3.3, 3.4, 4.1, 4.3, 4.6 |
| **Time** | 2 hours: **Section A** theory (45 min) + **Section B** practical (75 min) |
| **Marks** | Section A: 20 (answer with `labctl exam 10`) · Section B: 10 (marked automatically by `labctl check 10`) |
| **Rules** | Closed book: no lab sheets, notes or other people. You *may* use `?` and the device help. |

```bash
labctl hello 10
labctl start-lab 10
labctl exam 10            # Section A (theory)
```

Section A is answered with `labctl exam 10`. Section B notes go in `my-work/answers/lab10.md`.

---

## Section A · Theory (20 marks, 1 mark each, 45 minutes)

20 scenario questions, all multiple choice. You answer them **inside the codespace**, one question at a time:

```bash
labctl exam 10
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
| take a break / leave | `q` saves everything. Run `labctl exam 10` again to carry on |

- **Nothing is lost.** Every answer is saved the moment you type it, even if the codespace disconnects.
- **No marks are taken off** for wrong answers, so answer every question. The review screen shows any you skipped.
- **Your options are shuffled.** Your neighbour's "B" isn't your "B", so don't compare.
- After `SUBMIT` your answers are uploaded and locked. `labctl exam 10 --receipt` shows what you handed in.
- Your lecturer has the answer key; it's not in this kit.

Then do Section B in the same codespace (`labctl start-lab 10` if you haven't yet).

---

## Section B · Practical: repair the branch office (10 marks)

![Lab 10 topology](img/lab10-topology.svg)

**The design (this is correct, and you must not change it):**

| Device | Should be |
|---|---|
| SW1 | VLAN 10 STAFF on e1, VLAN 20 STUDENTS on e2, **e8 trunk to R1 carrying 10 and 20** |
| R1 e0.10 / e0.20 | 192.168.10.1/24 / 192.168.20.1/24 (gateways) |
| R1 e1 ↔ R2 e0 | 10.0.12.1/30 ↔ 10.0.12.2/30 |
| R2 e1 | 172.16.2.1/24, server LAN |
| OSPF | **single area 0**; R1 RID 1.1.1.1, R2 RID 2.2.2.2; every subnet above advertised |
| PC1 | static 192.168.10.11/24, gateway .1 |
| PC2 | **DHCP** from R1: pool 192.168.20.100-150, gateway 192.168.20.1 (config file: `my-work/lab10/dnsmasq.conf`) |
| SRV | 172.16.2.10/24, gateway 172.16.2.1, web page on port 80 |

**The help-desk tickets:**

1. *"Student PCs in VLAN 20 never get an IP address."*
2. *"Staff (PC1) can't reach the branch server at 172.16.2.10."*

There are **five faults**, each worth 2 marks. Diagnose before you change anything.

Useful checks: `net SW1 show interfaces trunk` · `net R1 show interface brief` · `net R1 show ip ospf neighbor` · `net R2 show running-config` · `net R1 show ip route` · `net PC2 dhcp` · `sudo cat /run/netlab/dnsmasq-R1.log`

Start the DHCP server (and restart it after any change to its file) with:

```bash
net R1 dhcp-server my-work/lab10/dnsmasq.conf
```

In `my-work/answers/lab10.md`, under **Practical notes**, write one line per fault: *where it was, how you found it, the command that fixed it.*

```bash
labctl check 10     # as often as you like
labctl submit 10    # before the time is up
```
