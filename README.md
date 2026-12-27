# llm-prisoners-dilemma
Introductory experiment on LLM cooperation in the iterated prisoner's dilemma.

An introductory exploratory project to evaluate the behaviour of LLMs in the prisoner’s dilemma. Using Google Colab with an NVIDIA T4 GPU, Qwen2.5-1.5B-Instruct was downloaded via Hugging Face.

The reward matrix was programmed in Python and two agents were created with separate contexts, each having to choose between cooperating and defecting. Ten rounds were simulated under two conditions: with and without memory (of previous decisions). Cooperation was 4 times higher (40% vs 10%) without memory. 
