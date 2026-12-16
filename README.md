# Raghav Sharma

I build Python tools to check what AI agents do. I also study how well models predict brain activity when people listen to stories.

## [Agent Receipts](https://agentreceipts.tech/)

In the [demo](https://agentreceipts.tech/#demo), you move an appointment from Tuesday to Thursday. Both memory stores say they saved the change. Open a new session and only one remembers Thursday.

In a separate [test with CrewAI 1.15.44](https://github.com/Yatsuiii/reproduction-receipts/blob/main/agent-receipts/results/crewai_example.json), a failing tool ran six times. CrewAI’s step callback showed one call. My [Python SDK](https://github.com/Yatsuiii/reproduction-receipts/tree/main/agent-receipts) records each attempt at the tool itself, including errors. It signs the records so someone else can check them offline.

## NeuroAI

**[StillHere](https://github.com/Yatsuiii/stillhere)** helps labs plan fMRI experiments. In [public data from 22 listeners](https://github.com/Yatsuiii/stillhere/blob/main/results/d20_notthefall.json), TRIBE v2’s predictions tracked language responses better for the original story than for a version with the sentences shuffled. [Try StillHere](https://stillhere-deploy.vercel.app/)

**[BrainConnect-ASD](https://github.com/Yatsuiii/Brain-Connectivity-GCN)** tests how well a graph neural network classifies fMRI scans from a site it never saw during training. It won the Fine-Tuning track at the 2026 AMD Developer Hackathon.

## Merged contributions

- [A2A Python](https://github.com/a2aproject/a2a-python/pull/1366): Fixed a race that could leave a failed task marked as submitted.
- [DataHub](https://github.com/datahub-project/datahub/pull/18826): Fixed partial incident updates that cleared fields the caller left out.
- [cMCP](https://github.com/agentrust-io/cmcp/pull/779): Added optional TPM sealing for the TRACE signing key.

I take on fixed-price agent reliability audits. We agree on the scope by email, and I send a written report. [battyrises@gmail.com](mailto:battyrises@gmail.com)
