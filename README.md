# Podcast Generator - Docker Cagent Configuration

This project uses **Docker Cagent** (Collaborative Agent) to orchestrate an AI-powered podcast creation workflow. The configuration defines a multi-agent system that researches topics, writes scripts, and produces professional podcast content.

## Overview

The `sunnynagavo55_podcastgenerator.yaml` file defines a hierarchical agent system that works together to create engaging podcast content:

- **Podcast Director (root)**: Orchestrates the entire workflow
- **Researcher**: Gathers comprehensive information using web search
- **Scriptwriter**: Transforms research into professional podcast scripts

## Prerequisites

Before using this configuration, ensure you have:

1. **Docker** installed and running
2. **Docker Cagent** CLI installed
3. **GitHub Models API access** with a valid personal access token (PAT)

## Configuration Structure

### Agents

#### 1. Root Agent (Podcast Director)
- **Role**: Main orchestrator that coordinates the workflow
- **Model**: `github-model` (GPT-5 via GitHub Models)
- **Tools**: DuckDuckGo search via MCP gateway
- **Sub-agents**: Researcher and Scriptwriter
- **Responsibilities**:
  - Analyzes input requirements (topic, length, style, audience)
  - Delegates research tasks
  - Coordinates script creation
  - Generates text file output
  - Ensures quality control

#### 2. Researcher Agent
- **Role**: Information gathering specialist
- **Model**: `github-model` (GPT-5 via GitHub Models)
- **Tools**: DuckDuckGo search via MCP gateway
- **Responsibilities**:
  - Thorough topic research using web search
  - Finding current news, trends, and expert opinions
  - Gathering statistics, quotes, and examples
  - Fact-checking and source verification
  - Creating detailed research briefs

#### 3. Scriptwriter Agent
- **Role**: Content creation specialist
- **Model**: `github-model` (GPT-5 via GitHub Models)
- **Tools**: Filesystem access via MCP gateway
- **Responsibilities**:
  - Transforming research into conversational scripts
  - Creating natural dialogue and transitions
  - Structuring content (intro, body, outro)
  - Adding production notes and timing cues
  - Adapting tone for target audience

### MCP (Model Context Protocol) Integration

The configuration uses Docker MCP Gateway to provide agents with external capabilities:

- **DuckDuckGo Server**: Enables web search for research
- **Filesystem Server**: Allows script writing and file operations

## How to Use

### Basic Usage

Run the podcast generator using the Docker Cagent CLI:

```powershell
cagent run -f sunnynagavo55_podcastgenerator.yaml
```

Or use the shebang at the top of the file:

```powershell
./sunnynagavo55_podcastgenerator.yaml
```

### Providing Input

When you run the agent, provide your podcast requirements:

```powershell
cagent run -f sunnynagavo55_podcastgenerator.yaml --prompt "Create a 15-minute podcast about artificial intelligence in healthcare for a general audience"
```

### Example Prompts

Here are some example prompts you can use:

1. **Technology Podcast**:
   ```
   Create a 20-minute podcast about quantum computing for tech enthusiasts
   ```

2. **Business Podcast**:
   ```
   Generate a 10-minute podcast about startup funding trends in 2025 for entrepreneurs
   ```

3. **Educational Podcast**:
   ```
   Produce a 15-minute educational podcast about climate change solutions for high school students
   ```

### Workflow Execution

When you run the configuration:

1. **Director receives input**: Analyzes your podcast requirements
2. **Research phase**: Researcher agent uses DuckDuckGo to gather information
3. **Script creation**: Scriptwriter transforms research into a podcast script
4. **Output generation**: Final script is saved as a text file or printed

## Environment Variables

The configuration uses the following environment variable:

- **OPENAI_API_KEY**: Your GitHub Personal Access Token (PAT)
  - ⚠️ **Security Note**: Never commit your actual token to the repository
  - Set this as an environment variable or use a secrets manager

### Setting Up Environment Variables

For better security, use environment variables:

```powershell
$env:GITHUB_TOKEN = "your_github_pat_here"
```

Then update the YAML to reference it:
```yaml
env:
  OPENAI_API_KEY: ${GITHUB_TOKEN}
```

## MCP Gateway Commands

The configuration uses Docker to run MCP gateway servers:

### DuckDuckGo Search
```yaml
command: docker
args: ["mcp", "gateway", "run", "--servers=duckduckgo"]
```

### Filesystem Access
```yaml
command: docker
args: ["mcp", "gateway", "run", "--servers=filesystem"]
```

## Customization

### Changing the AI Model

To use a different model, update the `models` section:

```yaml
models:
  github-model:
    provider: openai
    model: openai/gpt-4  # Change model here
    base_url: https://models.github.ai/inference
```

### Adding More Tools

Add additional MCP servers to agent toolsets:

```yaml
toolsets:
  - type: mcp
    command: docker
    args: ["mcp", "gateway", "run", "--servers=duckduckgo,wikipedia,youtube"]
```

### Modifying Agent Behavior

Edit the `instruction` field for any agent to change its behavior, tone, or responsibilities.

## Output

The podcast generator produces:

- **Text file**: Complete podcast script with dialogue and production notes
- **Structured content**: Intro, main content, and outro sections
- **Production ready**: Includes timing cues and speaker directions

## Troubleshooting

### Common Issues

1. **Docker not running**
   ```
   Error: Cannot connect to Docker daemon
   Solution: Start Docker Desktop
   ```

2. **Invalid GitHub token**
   ```
   Error: Authentication failed
   Solution: Verify your GitHub PAT has correct permissions
   ```

3. **MCP gateway errors**
   ```
   Error: Failed to start MCP server
   Solution: Ensure Docker has internet access and can pull images
   ```

## Best Practices

1. **API Key Security**: Store sensitive tokens in environment variables
2. **Version Control**: Don't commit API keys to git repositories
3. **Input Clarity**: Provide clear, specific prompts for better results
4. **Review Output**: Always review and edit generated scripts
5. **Token Limits**: Be mindful of API usage and token limits

## Additional Resources

- [Docker Cagent Documentation](https://docs.docker.com/cagent/)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [GitHub Models API](https://github.com/features/models)

## License

This configuration is provided as-is for podcast creation purposes.

## Support

For issues or questions about:
- **Docker Cagent**: Check Docker documentation
- **MCP Gateway**: Visit the MCP protocol website
- **GitHub Models**: Refer to GitHub Models documentation

---

**Happy Podcasting! 🎙️**
