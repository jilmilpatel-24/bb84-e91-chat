# BB84 and E91 chat

A small two-person chat app where the AES key comes from a simulated quantum key exchange, using either BB84 or E91. I made it for a group paper on secure military chat, and used it to compare the two protocols.

Everything runs on the Qiskit Aer simulator, on one computer. There is no real quantum channel or network.

![Chat window](images/chat_user1.png)

## How it works

1. Both users sign up in their own window.
2. A key exchange runs (BB84 with 20 qubits, or E91 with 20 Bell pairs). Only the bits where both sides picked the same basis are kept.
3. Those bits are hashed with SHA-256 to get the AES key.
4. Messages are encrypted with AES-CBC and passed to the other window through a queue.

In the BB84 version, each message also has a 30% chance of being "intercepted". One byte gets corrupted, the sender sees a warning and the message isn't delivered.

## Setup

I ran it on Python 3.11 with Qiskit 1.4. It needs Tkinter, which some Python installs don't include.

```bash
pip install -r requirements.txt
jupyter notebook
```

## Running

`BB84andE91.ipynb` has two cells, the first is BB84 and the second is E91. Each one is a full app, so run only the one you want. Two sign up windows open, called User1 and User2. Use any password and keep the usernames as they are.

Each key exchange adds a row to `qkd_parameters.xlsx` or `e91_qkd_parameters.xlsx` in the same folder.

`plots.ipynb` makes the graphs from the saved runs in `results/`.

## Results

Average of 10 sessions each:

| | BB84 | E91 |
|---|---|---|
| Qubits / pairs sent | 20 | 20 |
| Bits kept | 10.2 (51%) | 7.3 (36.5%) |
| Key loss rate | 0.49 | 0.64 |
| Time | 0.14 s | 1.94 s |

![Comparison plots](results/comparison.png)

BB84 keeps more bits because there are 2 bases to pick from, so they match about 1/2 of the time. My E91 has 3, so it's about 1/3. With only 20 per session the numbers move around a lot between runs.

E91 is slower here because my code runs a separate circuit for every pair, while BB84 puts all 20 qubits in one circuit. So the time is about this code, not the protocols themselves.

## Limitations

This is a demo, don't use it for anything that needs to be secure.

- "QBER" in the spreadsheets and plots is the fraction of bits thrown away because the bases didn't match, so it's the same number as the key loss rate. It is not the usual error rate between Alice's and Bob's bits. The simulation has no noise.
- `Eavesdropping_Detected` is a random flag, not something measured from the qubits.
- In BB84, Bob's basis is only used to choose which bits to keep. It isn't applied in the circuit before measuring, and both users get the same key directly.
- E91 has no CHSH (Bell) test yet.
- Passwords and keys are only kept in memory.

## To do

- apply Bob's basis in the BB84 circuit and compare Alice's and Bob's bits for a real QBER
- add an eavesdropper that measures the qubits
- CHSH test for E91
- run the E91 pairs together instead of one circuit each, to make the timing fair
