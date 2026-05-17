# Public Test Dataset Links

The released workflow removes embedded production URLs. For reproduction and testing, use public benchmark sources such as:

| Dataset / source | Purpose | Link |
| --- | --- | --- |
| GPTScan-Top200 | Benign control set for false-positive evaluation | [MetaTrustLabs/GPTScan-Top200](https://github.com/MetaTrustLabs/GPTScan-Top200) |
| GPTScan-Web3Bugs | Risky smart-contract benchmark examples | [MetaTrustLabs/GPTScan-Web3Bugs](https://github.com/MetaTrustLabs/GPTScan-Web3Bugs) |
| C4Audit | Human-audited smart-contract benchmark data | [Zenodo record](https://zenodo.org/records/17571170) |
| Code4rena | Public audit contest reports and risky-contract references | [Official site](https://code4rena.com/) |

## Recommended Testing Pattern

1. Use a benign dataset such as GPTScan-Top200 to measure false positives.
2. Use risky-contract samples such as GPTScan-Web3Bugs or C4Audit / Code4rena-derived samples to measure recall.
3. Keep train, tuning, and final evaluation splits separate.
4. Record the exact dataset revision, model version, and prompt version for every run.
