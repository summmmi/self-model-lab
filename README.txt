SELF MODEL LAB V3.0 — Research Workbench

WHAT THIS IS
A browser-only, deterministic, inspectable toy agent architecture for testing causal hypotheses about functional mechanisms related to consciousness theories. It does not test or prove subjective experience and does not call an LLM. There is no API key and no token cost.

MODULES
Perception, recurrent update, global workspace, higher-order monitor, attention schema, temporal memory, body coupling, action planner, value regulation (conceptual label; current simulator implements only limited state variables).

INTERVENTIONS
Recurrent processing, workspace broadcast, higher-order monitoring, attention schema, temporal memory, sensorimotor coupling. Paired batch runner executes baseline and intervention with matched seeds, exports JSON/CSV.

DEPLOY
Replace the repository-root index.html with this ZIP's index.html and commit. GitHub Pages will publish it at the existing project URL.

IMPORTANT SCIENTIFIC LIMITATIONS
- This is an explicit toy computational model, not a neural model or LLM.
- Module names are theory-inspired operationalizations, not faithful implementations of full theories.
- The simulator currently has a simple 2D point agent and deterministic dynamics. It is useful for validating the experiment workflow and causal intervention instrumentation, not for making claims about consciousness.
- Batch outcomes are determined by the simulator's equations. They are not empirical findings about AI systems.
- Before research claims, define preregistered predictions, implement independent and selective interventions, validate that control conditions match input/compute budgets, and replicate on an inspectable model and/or real agent architecture.
