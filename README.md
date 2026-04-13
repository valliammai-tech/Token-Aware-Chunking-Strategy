# Token-Aware-Chunking-Strategy
A scalable Python framework for token-aware chunking of nested JSON data to optimize LLM inputs and prevent token limit failures.

🚀 Token-Aware JSON Chunking for LLM Optimization

This project provides a production-ready Python solution to handle large and complex nested JSON datasets for Large Language Model (LLM) workflows by ensuring inputs stay within token limits.

📌 Problem Statement

When working with LLMs (such as OpenAI / Azure OpenAI), input token limits can cause:

API failures
Incomplete processing
Manual effort to restructure large datasets

This becomes especially challenging with deeply nested JSON structures used in technical documentation and engineering data.

💡 Solution Overview

This repository implements a token-aware preprocessing framework that:

Dynamically calculates token usage using tiktoken
Recursively splits nested JSON into LLM-compliant chunks
Preserves critical metadata for context continuity
Handles edge cases and overflow scenarios gracefully
Supports seamless integration with OpenAI / Azure OpenAI APIs
🏗️ Key Features

✅ Token-aware chunking based on real tokenizer
✅ Recursive handling of hierarchical JSON
✅ Context preservation across chunks
✅ Fail-safe handling for oversized inputs
✅ Modular and reusable design
✅ Ready for LLM pipeline integration

⚙️ Tech Stack
Python
OpenAI / Azure OpenAI SDK
tiktoken for token estimation
JSON-based structured data processing
📂 How It Works
Load nested JSON data
Estimate token count per structure
Split into smaller chunks if limits are exceeded
Maintain minimal parent metadata for continuity
Export chunked JSON files for LLM consumption
▶️ Usage
git clone https://github.com/your-username/token-aware-json-chunking-llm.git
cd token-aware-json-chunking-llm
pip install -r requirements.txt

data = load_json("input.json")
chunks = chunk_nested_parts(data)
write_chunks_to_files(chunks)

📈 Use Cases
AI-assisted technical documentation
Document intelligence systems
Processing engineering BOM / hierarchical data
Any LLM workflow requiring structured large input handling
🎯 Impact
Eliminates manual data restructuring
Prevents token overflow errors
Improves reliability of LLM pipelines
Enables scalable AI data processing
🔮 Future Enhancements
Dynamic prompt optimization
Streaming chunk processing
Integration with vector databases
Intelligent summarization pipelines
🤝 Contribution

Contributions are welcome! Feel free to open issues or submit pull requests.
