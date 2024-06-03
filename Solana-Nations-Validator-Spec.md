## Hardware Recommendations

The hardware recommendations below are provided as a guide.  Operators are encouraged to do their own performance testing.

**NOTE**: These recommendations may be out of date as the network grows and resource requirements change.

Ref: https://docs.solanalabs.com/operations/requirements

- CPU
  - 12 cores / 24 threads, or more (16/32 recommended)
  - 2.8GHz base clock speed, or faster (3.0Ghz+ recommended)
  - SHA extensions instruction support
    - AMD Gen 3 or newer
      - Known to work:
        - **Bare minimum**: Epyc Gen 2: 7402
        - **Current baseline**: Epyc Gen 3: 7443p, 7313, 74F3
        - **Recommended for Futureproofing**: Epyc Gen 4: 9554, 9354, 9274, 9174. TR: 7965wx
    - Intel Ice Lake or newer
      - Should work: Xeon Gold 6[45]xx, and Xeon Platinum
  - AVX2 instruction support (to use official release binaries, self-compile
    otherwise)
  - Support for AVX512f is helpful
- RAM
  - 256GB or more
  - Error Correction Code (ECC) memory is suggested
  - Motherboard with 512GB capacity suggested
- Disk
  - PCIe Gen3 x4 NVME SSD, or better
  - Accounts: 500GB, or larger. High TBW (Total Bytes Written)
  - Ledger: 1TB or larger. High TBW suggested
  - Snapshots: 250GB or larger. High TBW suggested
  - OS: (Optional) 500GB, or larger. SATA OK
  - The OS may be installed on the ledger disk, though testing has shown better
    performance with the ledger on its own disk
  - Accounts and ledger _can_ be stored on the same disk, however due to high
    IOPS, this is not recommended
  - The Samsung 970 and 980 Pro series SSDs are popular with the validator community
- GPUs
  - Not necessary at this time
  - Operators in the validator community do not use GPUs currently


Here is where to order it

Here are the datacenters

Here is how much it costs