🚀 Gemma 3 Chatbot (Custom Inference Implementation)

📌 Overview
This project demonstrates a conversational AI chatbot built using Google Gemma 3 with direct model.generate() inference (no pipeline abstraction).

The chatbot:
Uses Hugging Face Transformers
Implements manual tokenization
Uses PyTorch inference mode for optimized generation
Removes prompt echo manually
Runs in an interactive chat loop

🧠 Model Used
google/gemma-3-1b-it (Instruction-Tuned)

⚙️ Tech Stack
Python
PyTorch
Hugging Face Transformers
LLM Inference (Manual control)
GPU / CPU compatible

🏗 Architecture Flow
User Input → Tokenizer → Model.generate() → Slice Output → Decode → Display Response

💻 Key Features
✔ Direct LLM generation using model.generate()
✔ Controlled token slicing to remove prompt echo
✔ Deterministic or sampling-based generation
✔ Interactive CLI loop
✔ Efficient inference with torch.inference_mode()

📈 Learning Outcome
This project demonstrates:
Low-level LLM inference handling
Prompt slicing techniques
Efficient token management
Interactive AI application building

Subrata Kumar Patel (2026)
