# LLM-powered Agentic 6G Cross-Domain Negotiation

This project simulates negotiation between LLM-powered RAN (energy-saving) and Edge (latency-assurance) agents. A digital twin validates proposals and counter-proposals, and experiments compare negotiation strategies with and without collective memory and debiasing.

<img width="661" height="505" alt="Project overview" src="https://github.com/user-attachments/assets/c72f0168-9a94-40b9-8cf7-37a367c590c6" />

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── pyproject.toml                 # Package metadata and Python dependencies
├── requirements.txt               # Editable install entry point
├── data/
│   └── traffics.xlsx              # eMBB and URLLC traffic input
├── docs/
│   └── 6G_CB_BSR.md               # Concept note: contention-based BSR
├── results/                       # Generated simulation cache and plots
└── src/
    └── agentic_6g/
        ├── __init__.py
        ├── a2a.py                 # Agent-to-agent negotiation orchestration
        ├── agents.py              # RAN and Edge agent specializations
        ├── collective_memory.py   # Negotiation strategy memory
        ├── config.py              # Simulation constants
        ├── digital_twin.py        # Proposal validation model
        ├── e2_api_tool.py         # Agent-facing network simulator interface
        ├── llm_agent.py           # Base LLM agent
        ├── main.py                # Simulation entry point and plotting
        ├── negotiation_parser.py  # Negotiation message parsing
        └── network_simulator.py  # Network model and traffic loading
```

Python modules live in the `src/agentic_6g/` package, input data in `data/`, and generated output in `results/`. The traffic workbook and output locations are resolved relative to the project, so the simulation can be launched from any working directory.

## Getting started

1. Install the project and its dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Set `GOOGLE_API_KEY` in your environment to enable Gemini agent calls.

3. Run the simulation:

   ```bash
   python -m agentic_6g.main
   ```

The first run executes the simulation and writes `results/simulation_results.pkl` and plots to `results/`. Later runs reuse the cached results. Remove that pickle file to rerun the experiment. The default experiment uses the trial count configured in `src/agentic_6g/config.py`.

The simulator reads the `eMBB` and `URLLC` columns in `data/traffics.xlsx`. If the workbook or expected columns are unavailable, it logs a warning and uses generated fallback traffic.

## Additional 6G concept

See [docs/6G_CB_BSR.md](docs/6G_CB_BSR.md) for a conceptual contention-based Buffer Status Report flow intended to reduce reliance on PUCCH Scheduling Requests.

## Citation

If you use this code or any modified part of it, please cite:

```bibtex
@ARTICLE{11517469,
  author={Chergui, Hatim and Rezazadeh, Farhad and Debbah, Merouane and Verikoukis, Christos},
  journal={IEEE Open Journal of the Communications Society},
  title={A Tutorial on Cognitive Biases in Agentic AI-Driven 6G Autonomous Networks},
  year={2026},
  volume={7},
  number={},
  pages={5214-5240},
  keywords={Memory;Modeling;Cognition;Cognitive systems;Radio access networks;Regional area networks;Large language models;Planning;Tools;Proposals;6G;agentic AI;bias;network automation},
  doi={10.1109/OJCOMS.2026.3692946}
}
```
