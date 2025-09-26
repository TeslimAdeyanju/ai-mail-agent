# AI Mail Agent - 7-Day AI Agent Development Course

A comprehensive AI agent development project following a 7-day intensive course. This project demonstrates building an intelligent AI agent capable of processing GitHub repositories, implementing search capabilities, and providing intelligent responses through function calling and reasoning.

## 📅 **7-Day Development Journey**

### **Day 1: Ingest and Index Your Data** ✅

Extract documentation and code from any GitHub repo

- Fetch GitHub repository content
- Extract documentation  
- Prepare data for search
- **Deliverable**: Your project data downloaded and ready to be processed

### **Day 2: Intelligent Processing for Data**

Use AI to prepare data for search

- Cut and chunk your data for better search
- Split big documents using paragraphs and sections
- Apply intelligent chunking with AI
- **Deliverable**: Your project data fully processed and ready for search

### **Day 3: Add Search**

Implement both lexical and semantic search capabilities

- Build lexical search for exact matches and keywords
- Implement semantic search using embeddings
- Combine them with hybrid search
- **Deliverable**: Working search system you can query about your project

### **Day 4: Agents and Tools**

Add reasoning and function calling for intelligent responses

- Use OpenAI API for function calling
- Define tools for the agent
- Build agents with Pydantic AI
- **Deliverable**: Agent that can answer questions about your database

### **Day 5: Offline Evaluation and Testing**

Test, interpret, and improve before deploying

- Create evaluation datasets for your specific use case
- Evaluate your search performance
- Use AI to evaluate your agents
- **Deliverable**: Thoroughly tested agent with performance metrics

### **Day 6: Publish Your Agent**

Deploy the application with accessibility in mind

- Create UI for your agent with Streamlit
- Publish it on the Internet
- **Deliverable**: Live, accessible AI agent available on the web

### **Day 7: Share Results**

Create portfolio content and share your journey

- Write a project README
- Create demo videos and screenshots
- Share progress on social media
- Add to your portfolio with technical details
- Receive certificate of completion
- Get feedback
- **Deliverable**: Portfolio-ready project with social proof, community engagement, and certificate of completion

## 🚀 Features

- **Repository Download**: Automatically downloads entire GitHub repositories as ZIP files
- **Intelligent Data Processing**: AI-powered chunking and document preparation
- **Hybrid Search**: Combines lexical and semantic search capabilities
- **Function Calling**: OpenAI-powered agents with reasoning abilities
- **Pydantic AI Integration**: Structured agent development framework
- **Streamlit UI**: User-friendly web interface for agent interaction
- **Evaluation Framework**: Comprehensive testing and performance metrics
- **Production Ready**: Deployed and accessible AI agent

## 📋 Requirements

- Python 3.7+
- Required packages:
  - `requests` - For HTTP requests to GitHub
  - `python-frontmatter` - For parsing YAML frontmatter in markdown files
  - `openai` - For AI-powered processing and function calling
  - `pydantic-ai` - For structured agent development
  - `streamlit` - For web UI deployment
  - `sentence-transformers` - For semantic search embeddings
  - `scikit-learn` - For hybrid search implementation

## 🛠️ Installation

1. Clone this repository:

```bash
git clone https://github.com/TeslimAdeyanju/ai-mail-agent.git
cd ai-mail-agent
```

1. Install dependencies:

```bash
pip install -r requirements.txt
# Or install individually:
pip install requests python-frontmatter openai pydantic-ai streamlit sentence-transformers scikit-learn
```

## 💻 Usage

### Basic Example

```python
import io
import zipfile
import requests
import frontmatter

# Load the function
from ai_mail_agent import read_repo_data

# Download and process a repository
data = read_repo_data('microsoft', 'ML-For-Beginners')

# Display results
print(f"Found {len(data)} markdown files")
for doc in data[:3]:  # Show first 3 files
    print(f"File: {doc['filename']}")
    print(f"Content preview: {doc['content'][:100]}...")
```

### Function Parameters

- `repo_owner` (str): GitHub username or organization name
- `repo_name` (str): Repository name

### Return Value

Returns a list of dictionaries, each containing:

- `content`: The markdown content (without frontmatter)
- `filename`: The original file path in the repository
- Any YAML frontmatter fields as additional dictionary keys

## 🎯 Use Cases

- **Intelligent Documentation Assistant**: AI agent that understands and answers questions about any codebase
- **Repository Analysis**: Deep semantic understanding of project documentation and code
- **Developer Support**: Automated support agent for open-source projects
- **Knowledge Management**: Convert repositories into interactive knowledge bases
- **Code Understanding**: AI-powered code explanation and documentation generation
- **Learning Assistant**: Help developers understand complex codebases through conversation

## 📚 Suggested Repositories for Testing

### Documentation Repositories

- `microsoft/vscode-docs` - VS Code documentation
- `github/docs` - GitHub documentation
- `vercel/next.js` - Next.js documentation

### FAQ/Knowledge Base

- `DataTalksClub/faq` - Data science FAQ
- `sindresorhus/ama` - Ask Me Anything format

### Course Materials

- `microsoft/ML-For-Beginners` - Machine learning course
- `microsoft/Web-Dev-For-Beginners` - Web development course

## 🔧 Technical Details

The tool uses GitHub's codeload service to download repositories as ZIP files:

```url
https://codeload.github.com/{owner}/{repo}/zip/refs/heads/main
```

### Processing Flow

1. Downloads repository ZIP file via HTTP request
2. Creates in-memory ZipFile object
3. Filters for `.md` and `.mdx` files only  
4. Parses each file with python-frontmatter
5. Extracts content and metadata into structured format
6. Returns processed data as list of dictionaries

## ⚠️ Limitations

- Only processes public repositories
- Assumes `main` branch (not `master` or other default branches)
- Large repositories may consume significant memory
- Rate limiting may apply for frequent requests

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Special thanks to [Alexey Grigorev](https://github.com/alexeygrigorev)** for the intelligent reasoning and methodology behind creating working AI agents
- Inspired by the 7-day AI Agent Development intensive course
- Built following best practices for production AI applications
- Uses cutting-edge AI technologies for intelligent document processing and reasoning

## 📞 Contact

**Teslim Adeyanju** - [info@adeyanjuteslim.co.uk](mailto:info@adeyanjuteslim.co.uk)

**GitHub Profile**: [https://github.com/TeslimAdeyanju](https://github.com/TeslimAdeyanju)

**Project Link**: [https://github.com/TeslimAdeyanju/ai-mail-agent](https://github.com/TeslimAdeyanju/ai-mail-agent)

---

⭐ Star this repository if you find it helpful!
