Week 9 – BERT vs GPT-2: Real Attention Visualization
Project Overview
This project demonstrates and compares the attention mechanisms of two popular Transformer models: BERT and GPT-2.

Using PyTorch and Hugging Face Transformers, the program extracts actual post-softmax attention weights from both models and visualizes them using heatmaps.

The experiment helps understand how BERT and GPT-2 focus on different tokens while processing a sentence.
Objectives
- Load pretrained BERT and GPT-2 models.
- Tokenize a user-provided sentence.
- Extract actual attention weights from the last Transformer layer.
- Visualize attention patterns using heatmaps.
- Compare bidirectional and causal attention mechanisms.
Technologies Used
- Python – Programming language.
- PyTorch – Model execution and tensor operations.
- Hugging Face Transformers – Loading pretrained BERT and GPT-2 models.
- Matplotlib – Visualization.
- Seaborn – Attention heatmap generation.
Models Used
ModelDescriptionBERT (bert-base-uncased)Uses bidirectional attention to consider both previous and future tokens.GPT-2 (gpt2)Uses causal attention to consider only previous tokens and the current token.
Working Procedure
1. Import the required Python libraries.
2. Load pretrained BERT and GPT-2 tokenizers and models.
3. Accept a sentence from the user.
4. Convert the sentence into tokens and input IDs.
5. Pass the tokenized input through both models.
6. Extract attention weights from the last Transformer layer.
7. Select the attention head for visualization.
8. Generate separate heatmaps for BERT and GPT-2.
9. Display observations comparing their attention patterns.
Attention Visualization
The program generates two heatmaps:
- BERT Heatmap: Shows how each token attends to other tokens on both sides.
- GPT-2 Heatmap: Shows how each token attends only to previous tokens and itself.
Understanding the Heatmap
- X-axis: Key tokens (tokens being attended to).
- Y-axis: Query tokens (tokens doing the attending).
- Color intensity: Represents the attention weight.
- Higher attention weight indicates stronger attention to a particular token.
Each row contains attention weights that sum approximately to 1.
Key Observations
1. BERT uses bidirectional attention.
2. GPT-2 uses causal attention.
3. GPT-2 cannot attend to future tokens.
4. Different attention heads can capture different relationships between tokens.
5. Attention weights represent how information is distributed across tokens.
Installation
Install the required dependencies:
pip install torch transformers matplotlib seaborn
Execution
Run the Python program:
python main.py
Enter a sentence when prompted. Press Enter to use the default sentence configured in the program.

The program loads both models and displays their respective attention heatmaps.

Note: An internet connection is required initially to download the pretrained models from Hugging Face. The models are cached for subsequent runs.
Expected Outcome
The experiment produces attention heatmaps for BERT and GPT-2, demonstrating the difference between bidirectional and causal attention mechanisms in Transformer architectures.
Conclusion
This experiment provides a visual understanding of how attention works in Transformer models. By comparing BERT and GPT-2, we can observe how different attention mechanisms influence the way language models process and understand sequences of text.
