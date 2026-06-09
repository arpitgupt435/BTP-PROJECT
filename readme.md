# 🛡️ AEGIS: Autonomous Cyber Defense Framework

**AEGIS** is a self-evolving, autonomous cyber defense system that leverages an LLM-driven agentic loop, Generative Adversarial Networks (GANs), and Graph Neural Networks (GNNs) to continuously discover, simulate, and defend against zero-day network threats.

## 🧠 System Architecture

The framework operates on a continuous adversarial training loop consisting of three core subsystems:

1. **The Strategist (Agentic LLM - Llama):** 
   Automates continuous threat planning. It analyzes network topologies and previous detection failures to strategize novel, multi-stage cyberattack vectors.
2. **The Synthesizer (CWGAN):** 
   Translates the LLM's strategies into highly realistic, topologically accurate synthetic network traffic and cyberattack vectors.
3. **The Defender (GAGANET GNN):** 
   A specialized Graph Neural Network that performs layer-by-layer topological analysis to detect relational threats and advanced persistent intrusions.
4. **The Feedback Loop (XAI - GNNExplainer):** 
   Extracts explainable insights from the GNN's detection patterns and feeds them back to the LLM Strategist, closing the loop and forcing both the attacker and defender to continuously evolve.

## 🚀 Key Performance Metrics

Over the course of **1,115 real-time adversarial training cycles**, the system achieved the following benchmarks:

* **Synthetic Data Realism:** CWGAN achieved a Mean Wasserstein distance of `<0.045`, successfully preserving the topological signatures of complex attack classes.
* **Detection Accuracy:** The GAGANET GNN model achieved an overall accuracy of **99.26%** with a **99.97%** attack recall.
* **System Hardening:** Through continuous adversarial looping, the framework improved its zero-day threat detection rate from **33.01%** to **45.52%** against novel, LLM-mutated attacks.

## 🛠️ Tech Stack

* **Core Language:** Python
* **Generative AI:** Llama (Agentic Threat Planning)
* **Adversarial Network:** CWGAN (Continuous Wasserstein GAN)
* **Graph Deep Learning:** GAGANET GNN
* **Explainable AI:** GNNExplainer
* **Environment:** Kaggle / Jupyter Notebooks

