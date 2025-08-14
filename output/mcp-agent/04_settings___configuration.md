# Chapter 4: Settings & Configuration

In the previous chapter, [Chapter 3: MCP Server Interaction](03_mcp_server_interaction.md), we saw how our Agents can connect to external tool providers called MCP Servers, like `fetch` for web access or `filesystem` for file operations. We learned that the Agent needs instructions on *how* to run and communicate with these servers.

But how exactly do we provide these instructions? And what about other crucial details, like the API keys needed to talk to the LLM "brain" (like OpenAI or Anthropic, discussed in [Chapter 2: AugmentedLLM](02_augmentedllm.md))? We definitely don't want to hardcode sensitive API keys directly into our Python scripts!

This is where **Settings & Configuration** comes in. It's the central system for telling your `mcp-agent` application and its components how to behave.

## Motivation: The Application's Instruction Manual

Imagine building a complex robot. You wouldn't solder every connection detail and setting directly onto its circuit board. Instead, you'd have:

1.  **An Instruction Manual:** Describing which tools the robot can use, how its basic systems operate (like logging errors), and maybe its default language model.
2.  **A Secure Key Box:** Containing the passwords or keys needed to access external services (like connecting to the internet or a specific API).

`mcp-agent` uses a similar approach with configuration files. These files act as the instruction manual and the key box for your AI application. They let you define:

*   Which LLM provider to use (OpenAI, Anthropic, Azure, Bedrock) and your API key.
*   Which MCP Servers (tools like `fetch`, `filesystem`, `slack`, etc.) are available and the commands to run them.
*   How detailed the logging should be and where logs should go.
*   Default settings, like which specific LLM model to use (e.g., `gpt-4o-mini` vs `claude-3-haiku`).

This makes your application flexible (easy to change settings without changing code) and secure (keeps sensitive keys out of your main code).

## Key Concepts: The Configuration Files

`mcp-agent` primarily uses two YAML files (a human-readable data format) located in your project directory:

1.  **`mcp_agent.config.yaml` (or `mcp-agent.config.yaml`)**:
    *   **Purpose:** The main configuration file, like the application's instruction manual.
    *   **Contains:** General settings, MCP server definitions (how to run them), logging preferences, default models, telemetry settings, etc.
    *   **Safety:** Safe to commit to version control (like Git) as it *should not* contain sensitive information.

2.  **`mcp_agent.secrets.yaml` (or `mcp-agent.secrets.yaml`)**:
    *   **Purpose:** The secure "key box" for sensitive information.
    *   **Contains:** API keys (OpenAI, Anthropic, Azure, Bedrock, Slack tokens, etc.), database passwords, or any other secrets your application or servers might need.
    *   **Safety:** **NEVER commit this file to version control.** You should add its name to your `.gitignore` file to prevent accidentally exposing your keys.

`mcp-agent` automatically looks for these files when it starts up (usually when you initialize an `MCPApp`, covered in [Chapter 5: MCPApp](05_mcpapp.md)) and merges their contents. Settings in `secrets.yaml` override any conflicting non-sensitive settings defined in `config.yaml` (though typically they define different things).

## What You Can Configure (Examples)

Let's look at snippets from a typical `mcp_agent.config.yaml` file and explain what they do.

### 1. Configuring LLM Providers

You need to tell `mcp-agent` which LLM to use and potentially provide credentials.

**`mcp_agent.config.yaml`:**

```yaml
# Define settings for OpenAI
openai:
  # Set the default model to use for OpenAI calls
  default_model: "gpt-4o-mini"
  # Optional: Set base URL for OpenAI compatible APIs like Ollama
  # base_url: "http://localhost:11434/v1"

# Define settings for Anthropic (if you use it)
# anthropic:
#   default_model: "claude-3-haiku-20240307-v1:0"

# Define settings for Azure OpenAI (if you use it)
# azure:
#   default_model: "my-deployment-name" # Your deployment name acts as model
#   endpoint: "https://your-resource-name.openai.azure.com/"
#   api_version: "2024-02-01"

# Define settings for AWS Bedrock (if you use it)
# bedrock:
#   default_model: "anthropic.claude-3-haiku-20240307-v1:0"
#   aws_region: "us-east-1" # Optional: specify region
```

**Explanation:**

*   Sections like `openai:`, `anthropic:`, `azure:`, `bedrock:` define settings for specific LLM providers.
*   `default_model:` tells the [AugmentedLLM](02_augmentedllm.md) which model to use by default if you don't specify one in your code.
*   **Where's the API Key?** Notice the API key is missing! It belongs in the secrets file.

**`mcp_agent.secrets.yaml`:**

```yaml
# Store sensitive API keys here
openai:
  api_key: "sk-YOUR_OPENAI_API_KEY_HERE" # Replace with your actual key

# anthropic:
#   api_key: "sk-ant-YOUR_ANTHROPIC_API_KEY_HERE"

# azure:
#   api_key: "YOUR_AZURE_OPENAI_KEY_HERE"

# bedrock:
#   aws_access_key_id: "YOUR_AWS_ACCESS_KEY"
#   aws_secret_access_key: "YOUR_AWS_SECRET_KEY"
```

**Explanation:**

*   This file only contains the sensitive keys. `mcp-agent` will load both files and combine them, so the `OpenAIAugmentedLLM` gets both the `default_model` from `config.yaml` and the `api_key` from `secrets.yaml`.

### 2. Configuring MCP Servers

As we saw in [Chapter 3: MCP Server Interaction](03_mcp_server_interaction.md), we need to tell `mcp-agent` how to run the servers that provide tools.

**`mcp_agent.config.yaml`:**

```yaml
# Define settings for MCP components
mcp:
  # List the servers your application can use
  servers:
    # Configuration for a server named 'fetch'
    fetch:
      description: "Server for fetching web content"
      transport: stdio # How to talk to it (standard input/output)
      command: "uvx"   # Command to run (uvx is like npx but for python)
      args:            # Arguments for the command
        - "mcp-server-fetch" # The package to run

    # Configuration for a server named 'filesystem'
    filesystem:
      description: "Server for accessing local files"
      transport: stdio
      command: "npx"   # Use npx for Node.js based servers
      args:
        - "-y" # Auto-confirm npx install
        - "@modelcontextprotocol/server-filesystem" # The npm package
      # Optional: Define accessible directories (roots)
      roots:
        - uri: "file:///path/to/allowed/folder" # IMPORTANT: Must start with file://
          name: "my_project_files"
          # server_uri_alias: "file:///data" # Optional: How the server sees the path
```

**Explanation:**

*   The `mcp.servers:` section contains definitions for each server your Agents might use.
*   Each server gets a name (like `fetch`, `filesystem`). This is the name used in `Agent(server_names=["fetch", ...])`.
*   `transport:`, `command:`, `args:` tell the `MCPConnectionManager` how to launch and communicate with the server process.
*   `roots:` (especially for `filesystem`) defines which local directories the server is allowed to access, enhancing security. The `uri` *must* start with `file://`.

### 3. Configuring Logging

You can control how much information `mcp-agent` logs and where it goes.

**`mcp_agent.config.yaml`:**

```yaml
# Define logging settings
logger:
  # Where to send logs (can be a list: [console, file, http])
  transports: [console, file]

  # Minimum level of messages to log (debug, info, warning, error)
  level: debug # Log detailed messages during development

  # Show a progress bar for long operations?
  progress_display: true

  # Settings specific to file logging
  path_settings:
    # Pattern for log filenames, {unique_id} is replaced
    path_pattern: "logs/mcp-agent-{unique_id}.jsonl"
    # What to use for {unique_id} ('timestamp' or 'session_id')
    unique_id: "timestamp"
    # Format if using timestamp
    timestamp_format: "%Y%m%d_%H%M%S" # e.g., logs/mcp-agent-20231027_103000.jsonl
```

**Explanation:**

*   `transports:` controls output destinations. `console` shows logs in your terminal, `file` writes them to a file.
*   `level:` sets the verbosity. `debug` is very detailed, `info` is standard, `warning` and `error` show only potential problems.
*   `path_settings:` provides fine-grained control over log file naming when using the `file` transport.

### 4. Other Settings

The config file can also control things like:

*   `execution_engine:`: Choose between `asyncio` (standard Python) or `temporal` (for distributed workflows, advanced).
*   `usage_telemetry:`: Enable/disable anonymized usage statistics reporting to help improve `mcp-agent`.
*   `otel:`: Configure OpenTelemetry for distributed tracing (advanced).

## How It Works: Loading Configuration

You usually don't need to load the configuration manually. When you create and run an `MCPApp` (see [Chapter 5: MCPApp](05_mcpapp.md)) or directly call the internal `get_settings()` function, `mcp-agent` automatically performs these steps:

1.  **Find Files:** It searches for `mcp_agent.config.yaml` (or `mcp-agent.config.yaml`) in the current working directory and then looks in parent directories until it finds one.
2.  **Find Secrets:** It looks for `mcp_agent.secrets.yaml` (or `mcp-agent.secrets.yaml`) in the *same directory* where the config file was found. If not found there, it searches again starting from the current directory up.
3.  **Load YAML:** It reads the contents of both files (if found) using a YAML parser.
4.  **Merge:** It intelligently merges the settings from both files. If the same setting exists in both (like `openai.api_key`), the value from `secrets.yaml` takes precedence.
5.  **Create Settings Object:** It uses the merged data to create an internal `Settings` object (defined using Pydantic models), which holds all the configuration values in a structured way. This `Settings` object is then used throughout the application.

This automatic discovery and merging makes it easy to manage your configuration across different projects and environments.

## Under the Hood: From YAML to Settings Object

Let's visualize the loading process:

```mermaid
sequenceDiagram
    participant UserCode as Your Code (e.g., MCPApp init)
    participant GetSettings as get_settings()
    participant FileSystem
    participant YamlParser
    participant SettingsModel as Settings Object

    UserCode->>GetSettings: Request settings
    GetSettings->>FileSystem: Find mcp_agent.config.yaml
    FileSystem-->>GetSettings: Return config file path
    GetSettings->>YamlParser: Load config file
    YamlParser-->>GetSettings: Return config data (dict)
    GetSettings->>FileSystem: Find mcp_agent.secrets.yaml (near config or search again)
    FileSystem-->>GetSettings: Return secrets file path (if found)
    alt Secrets file found
        GetSettings->>YamlParser: Load secrets file
        YamlParser-->>GetSettings: Return secrets data (dict)
        GetSettings->>GetSettings: Merge config & secrets data
    end
    GetSettings->>SettingsModel: Create Settings object from merged data
    SettingsModel-->>GetSettings: Return initialized Settings object
    GetSettings-->>UserCode: Return Settings object
```

**Code Glance:**

The core logic resides in `src/mcp_agent/config.py`.

1.  **The `Settings` Model:** This Pydantic `BaseSettings` class defines the expected structure of the configuration. YAML keys map to attributes here.

    ```python
    # --- Simplified from: src/mcp_agent/config.py ---
    from pydantic import BaseModel
    from pydantic_settings import BaseSettings, SettingsConfigDict
    # ... other imports like LoggerSettings, MCPSettings ...

    class OpenAISettings(BaseModel): # Example nested model
        api_key: str | None = None
        default_model: str | None = None
        # ... other fields ...

    class Settings(BaseSettings):
        # Tells pydantic how to load settings (e.g., from env vars too)
        model_config = SettingsConfigDict(
            env_nested_delimiter="__", # Allows ENV_VAR__NESTED_KEY
            # ... other config ...
        )

        # Top-level configuration sections
        mcp: MCPSettings | None = MCPSettings()
        openai: OpenAISettings | None = None
        anthropic: AnthropicSettings | None = None
        azure: AzureSettings | None = None
        bedrock: BedrockSettings | None = None
        logger: LoggerSettings | None = LoggerSettings()
        # ... other settings sections ...

        # Methods to find the config/secrets files
        @classmethod
        def find_config(cls) -> Path | None:
            # ... logic to search current dir and parents ...
            pass

        @classmethod
        def find_secrets(cls) -> Path | None:
            # ... logic to search ...
            pass
    ```

2.  **The `get_settings()` Function:** This function orchestrates finding, loading, merging, and creating the `Settings` object.

    ```python
    # --- Simplified from: src/mcp_agent/config.py ---
    import yaml
    from pathlib import Path

    _settings: Settings | None = None # Global cache

    def get_settings(config_path: str | None = None) -> Settings:
        global _settings
        if _settings: # Return cached version if already loaded
            return _settings

        merged_settings = {}
        config_file = Path(config_path) if config_path else Settings.find_config()

        # Load main config file
        if config_file and config_file.exists():
            with open(config_file, "r") as f:
                merged_settings = yaml.safe_load(f) or {}

            # Try to find and load secrets file
            secrets_file = Settings.find_secrets() # Simplified: uses find_secrets logic
            if secrets_file and secrets_file.exists():
                 with open(secrets_file, "r") as f:
                    yaml_secrets = yaml.safe_load(f) or {}
                    # Deep merge secrets ON TOP of config
                    merged_settings = deep_merge(merged_settings, yaml_secrets) # Recursive merge

        # Create the final Settings object using merged data
        _settings = Settings(**merged_settings)
        return _settings

    def deep_merge(base: dict, update: dict) -> dict:
        # ... recursive dictionary merging logic ...
        pass
    ```

The key takeaway is that YAML files provide a user-friendly way to define settings, which are then loaded and validated into a structured Python object (`Settings`) for the application to use.

## Conclusion

You've now learned about the crucial role of settings and configuration in `mcp-agent`:

*   Configuration allows you to customize application behavior without changing code.
*   It uses two main files: `mcp_agent.config.yaml` for general settings and `mcp_agent.secrets.yaml` for sensitive data like API keys.
*   **Crucially, always keep `secrets.yaml` out of version control (Git).**
*   You can configure LLM providers, MCP servers, logging, and more.
*   `mcp-agent` automatically finds, loads, and merges these files into a `Settings` object.

With configuration files, you can easily set up your Agents, connect them to the right LLMs and tools, and control how your application runs.

Now that we understand Agents, their LLM brains, how they talk to servers, and how everything is configured, let's look at the component that often brings all these pieces together to start the application: the `MCPApp`.

**Next:** [Chapter 5: MCPApp](05_mcpapp.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)