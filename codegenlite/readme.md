# 🧠 CodeGenLite – LoRA Fine-Tuned AI Coding Assistant

CodeGenLite is a lightweight AI Coding Assistant built using TinyLlama-1.1B-Chat and fine-tuned using LoRA (Low-Rank Adaptation) with PyTorch.  


This project demonstrates hands-on experience in:

- Large Language Model (LLM) fine-tuning
- Parameter-efficient training (LoRA)
- Custom instruction dataset design
- GPU-accelerated training using Google Colab
- Interactive inference pipeline

---

## 🚀 Project Overview

Base Model: TinyLlama-1.1B-Chat  
Framework: PyTorch + Hugging Face Transformers  
Fine-Tuning Method: LoRA (PEFT)  
Dataset Size: 100 curated instruction-response samples  
Languages Covered: Python (60%), Java (20%), C (20%)

The model was fine-tuned to specialize in:

- Writing functions
- Explaining code
- Debugging simple logic
- Multi-language code generation

---

## 🏗 Architecture

User Input  
→ Tokenizer  
→ TinyLlama Base Model (Frozen)  
→ LoRA Adapters (Trainable 0.1%)  
→ Generated Code Response  

Only 0.1% of parameters were updated during training.

---

## 📊 Training Details

- Trainable Parameters: ~1.1M  
- Total Model Parameters: ~1.1B  
- Trainable Percentage: 0.102%  
- Optimizer: paged_adamw_8bit  
- Epochs: 3  
- GPU: Google Colab (T4)

Loss decreased from ~13 → <0.2, indicating successful adaptation.

---

## 🧪 Sample Output

**Prompt:**

User: Write a Python function to check if a number is odd.


**Generated Output:**

```python
def is_odd(n):
    return n % 2 != 0
📂 Dataset Format

Each training sample follows chat-style instruction tuning:

User: <instruction>
Assistant:
<response>

Stored in JSON format for compatibility with Hugging Face datasets.

🛠 Technologies Used

PyTorch

Hugging Face Transformers

PEFT (LoRA)

Google Colab

Python

🎯 Key Learnings

Applied parameter-efficient fine-tuning to large LLMs

Managed GPU memory constraints using 4-bit quantization

Designed structured multi-language instruction dataset

Built interactive inference pipeline

📌 Future Improvements

Expand dataset size

Add advanced debugging capability

Deploy as web-based coding assistant

Quantize model for efficient CPU inference

👨‍💻 Author

Hari Ragavendiran R
Final Year ECE | Aspiring GenAI Engineer
