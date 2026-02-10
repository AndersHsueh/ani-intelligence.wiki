# Troubleshooting

> 📖 **Languages**: English only | [中文翻译征集中](https://github.com/AndersHsueh/Alice/issues) | [日本語翻訳募集中](https://github.com/AndersHsueh/Alice/issues)

Solutions to common problems with ALICE.

## Connection Issues

### Problem: "Failed to connect to LLM"

**Error Message**:
```
❌ Failed to connect to LLM
   Error: connect ECONNREFUSED 127.0.0.1:1234
```

**Causes**:
- LM Studio not running
- Wrong port or baseURL
- Firewall blocking connection

**Solutions**:

1. **Start LM Studio**:
   - Open LM Studio application
   - Load a model
   - Click "Start Server"
   - Verify server is running on port 1234

2. **Check baseURL in config**:
   ```bash
   # Open config
   notepad ~/.alice/settings.jsonc  # Windows
   nano ~/.alice/settings.jsonc     # macOS/Linux
   
   # Verify:
   {
     "llm": {
       "baseURL": "http://localhost:1234/v1"  # Must be correct
     }
   }
   ```

3. **Test connection manually**:
   ```bash
   # Windows (PowerShell)
   Invoke-WebRequest http://localhost:1234/v1/models
   
   # macOS/Linux
   curl http://localhost:1234/v1/models
   ```

4. **Check firewall**:
   - Allow connections to localhost:1234
   - Disable firewall temporarily to test

---

### Problem: "Network timeout"

**Error Message**:
```
❌ Request timeout
   The LLM server is not responding
```

**Causes**:
- Server is overloaded
- Model is too large for your hardware
- Network issues

**Solutions**:

1. **Try smaller model**:
   - Use GPT-3.5-turbo instead of GPT-4
   - Load lighter models in LM Studio

2. **Increase timeout** (future feature):
   - Current timeout: 30 seconds
   - Contact support if consistently timing out

3. **Check system resources**:
   ```bash
   # Windows
   taskmgr  # Open Task Manager
   
   # macOS
   top      # Check CPU/RAM usage
   
   # Linux
   htop     # Install if needed: sudo apt install htop
   ```

---

## API Key Issues

### Problem: "Invalid API key"

**Error Message**:
```
❌ Authentication failed
   Invalid API key provided
```

**Causes**:
- Wrong API key
- API key not set
- Environment variable not loaded

**Solutions**:

1. **Verify API key**:
   - Check OpenAI dashboard: https://platform.openai.com/api-keys
   - Copy key exactly (starts with `sk-`)

2. **Check config file**:
   ```jsonc
   {
     "llm": {
       "apiKey": "sk-your-actual-key-here"  // No extra spaces!
     }
   }
   ```

3. **Use environment variable**:
   ```bash
   # Windows (PowerShell)
   $env:OPENAI_API_KEY="sk-your-key"
   
   # macOS/Linux (add to ~/.bashrc or ~/.zshrc)
   export OPENAI_API_KEY="sk-your-key"
   ```

4. **Restart ALICE**:
   - Exit and restart after changing config

---

### Problem: "API key environment variable not found"

**Error Message**:
```
❌ Environment variable $OPENAI_API_KEY not set
```

**Solutions**:

1. **Set environment variable**:
   ```bash
   # Windows (PowerShell) - Temporary
   $env:OPENAI_API_KEY="sk-your-key"
   
   # Windows (PowerShell) - Permanent
   [Environment]::SetEnvironmentVariable("OPENAI_API_KEY", "sk-your-key", "User")
   
   # macOS/Linux - Add to shell config
   echo 'export OPENAI_API_KEY="sk-your-key"' >> ~/.bashrc
   source ~/.bashrc
   ```

2. **Or hardcode in config** (less secure):
   ```jsonc
   {
     "llm": {
       "apiKey": "sk-your-actual-key"  // Direct key instead of $VAR
     }
   }
   ```

---

## Model Issues

### Problem: "Model not found"

**Error Message**:
```
❌ Model 'gpt-5' not found
```

**Causes**:
- Model name typo
- Model not available in your OpenAI plan
- Model not loaded in LM Studio

**Solutions**:

1. **Use "auto" mode**:
   ```jsonc
   {
     "llm": {
       "model": "auto"  // Let LM Studio choose
     }
   }
   ```

2. **Check available models**:
   ```bash
   # For OpenAI
   curl https://api.openai.com/v1/models \
     -H "Authorization: Bearer $OPENAI_API_KEY"
   
   # For LM Studio
   curl http://localhost:1234/v1/models
   ```

3. **Load model in LM Studio**:
   - Open LM Studio
   - Go to "Models" tab
   - Download and load a model
   - Start server

---

### Problem: "Function Calling not supported"

**Error Message**:
```
❌ This model does not support Function Calling
```

**Causes**:
- Model is too old
- Model doesn't support tools parameter
- LM Studio version is outdated

**Solutions**:

1. **Use compatible model**:
   - GPT-3.5-turbo-1106 or later
   - GPT-4 or later
   - Modern open-source models (Mistral, Llama 3)

2. **Update LM Studio**:
   - Download latest version: https://lmstudio.ai
   - Ensure Function Calling is enabled in settings

3. **Check model capabilities**:
   ```bash
   curl http://localhost:1234/v1/models | grep function
   ```

---

## Tool Execution Issues

### Problem: "Permission denied"

**Error Message**:
```
❌ Tool execution failed
   Error: EACCES: permission denied
```

**Causes**:
- Insufficient file permissions
- Protected system file
- Requires administrator access

**Solutions**:

1. **Check file permissions**:
   ```bash
   # Unix
   ls -la filename
   chmod +r filename  # Add read permission
   
   # Windows
   icacls filename
   ```

2. **Run as administrator**:
   ```bash
   # Windows (right-click Terminal → Run as Administrator)
   
   # Unix
   sudo alice  # Not recommended
   ```

3. **Change file location**:
   - Move to user-accessible directory
   - Use files in your home directory

---

### Problem: "File not found"

**Error Message**:
```
❌ readFile failed
   File not found: package.json
```

**Causes**:
- Wrong working directory
- File path typo
- Relative path issue

**Solutions**:

1. **Check current directory**:
   ```bash
   > You: Where am I?
   [📂 getCurrentDirectory] D:\projects\Alice
   ```

2. **Use absolute paths**:
   ```bash
   # Instead of: package.json
   # Use: D:\projects\Alice\package.json
   ```

3. **Verify file exists**:
   ```bash
   > You: List files here
   [📁 listFiles] ...
   ```

---

### Problem: "Command execution timeout"

**Error Message**:
```
❌ executeCommand failed
   Timeout after 30 seconds
```

**Causes**:
- Command takes too long
- Command is waiting for input
- Command has hung

**Solutions**:

1. **Cancel long-running command**:
   - Press Ctrl+C to interrupt

2. **Use background execution** (future feature):
   - Currently all commands have 30s timeout

3. **Split into smaller commands**:
   ```bash
   # Instead of: npm install
   # Try: npm install --package-name
   ```

---

## Configuration Issues

### Problem: "Failed to parse settings.jsonc"

**Error Message**:
```
❌ Configuration error
   Syntax error in settings.jsonc at line 5
```

**Causes**:
- Invalid JSON syntax
- Missing comma or bracket
- Invalid comment format

**Solutions**:

1. **Validate JSON**:
   - Use online validator: https://jsonlint.com
   - Check for missing commas between fields
   - Ensure all brackets match

2. **Reset to defaults**:
   ```bash
   # Delete config
   rm ~/.alice/settings.jsonc
   
   # ALICE will recreate on next run
   alice
   ```

3. **Common syntax errors**:
   ```jsonc
   // ❌ Wrong
   {
     "llm": {
       "model": "gpt-4"  // Missing comma
       "temperature": 0.7
     }
   }
   
   // ✅ Correct
   {
     "llm": {
       "model": "gpt-4",  // Added comma
       "temperature": 0.7
     }
   }
   ```

---

### Problem: "Invalid configuration value"

**Error Message**:
```
❌ Configuration error
   temperature must be between 0.0 and 2.0
```

**Solutions**:

1. **Check value ranges**:
   - `temperature`: 0.0 - 2.0
   - `maxTokens`: 1 - 32000
   - `dangerous_cmd`: true or false

2. **Fix invalid values**:
   ```jsonc
   {
     "llm": {
       "temperature": 0.7,  // Not 7.0
       "maxTokens": 2000    // Not -1 or 0
     }
   }
   ```

---

## Display Issues

### Problem: "Strange characters in output"

**Symptoms**:
- `�[0m` or similar characters
- Box-drawing characters not rendering
- Emoji not displaying

**Causes**:
- Terminal doesn't support Unicode/ANSI
- Wrong character encoding
- Old terminal emulator

**Solutions**:

1. **Use modern terminal**:
   - Windows: Windows Terminal (recommended)
   - macOS: iTerm2 or default Terminal.app
   - Linux: GNOME Terminal, Konsole, or Alacritty

2. **Check encoding**:
   ```bash
   # Should be UTF-8
   echo $LANG  # Unix
   chcp 65001  # Windows (sets UTF-8)
   ```

3. **Update terminal settings**:
   - Enable UTF-8 encoding
   - Enable ANSI escape sequences

---

### Problem: "Banner not displaying"

**Symptoms**:
- No ASCII art on startup
- Just plain text

**Causes**:
- Terminal too narrow
- Banner disabled
- CI environment detected

**Solutions**:

1. **Widen terminal**:
   - Resize terminal window to at least 80 columns

2. **Check if disabled**:
   ```bash
   # Banner shows by default
   alice
   
   # Unless you used:
   alice --no-banner
   ```

3. **Not a bug if**:
   - Running in CI/CD pipeline
   - Terminal width < 60 columns

---

## Performance Issues

### Problem: "ALICE is slow"

**Symptoms**:
- Responses take minutes
- High CPU/RAM usage
- System lag

**Causes**:
- Large model
- Limited hardware
- High temperature setting
- Network latency

**Solutions**:

1. **Use smaller model**:
   ```jsonc
   {
     "llm": {
       "model": "gpt-3.5-turbo"  // Faster than GPT-4
     }
   }
   ```

2. **Lower temperature**:
   ```jsonc
   {
     "llm": {
       "temperature": 0.3  // Faster, more focused
     }
   }
   ```

3. **Reduce max tokens**:
   ```jsonc
   {
     "llm": {
       "maxTokens": 1000  // Shorter responses
     }
   }
   ```

4. **Use local LM Studio**:
   - No network latency
   - Faster inference with good GPU

---

## Installation Issues

### Problem: "npm install fails"

**Causes**:
- Node.js version too old
- Network issues
- Missing build tools

**Solutions**:

1. **Update Node.js**:
   ```bash
   node --version  # Should be ≥ 18.0.0
   ```
   Download from: https://nodejs.org

2. **Clear npm cache**:
   ```bash
   npm cache clean --force
   npm install
   ```

3. **Install with different registry** (China):
   ```bash
   npm install -g alice-cli --registry=https://registry.npmmirror.com
   ```

---

### Problem: "Cannot find module 'alice-cli'"

**Error Message**:
```
❌ Error: Cannot find module 'alice-cli'
```

**Solutions**:

1. **Install globally**:
   ```bash
   npm install -g alice-cli
   ```

2. **Or run from source**:
   ```bash
   git clone https://github.com/AndersHsueh/Alice.git
   cd Alice
   npm install
   npm run dev
   ```

3. **Check PATH**:
   ```bash
   # Unix
   echo $PATH | grep npm
   
   # Windows
   echo %PATH%
   ```

---

## Getting More Help

### Still having issues?

1. **Check GitHub Issues**:
   https://github.com/AndersHsueh/Alice/issues

2. **Enable debug mode** (future feature):
   ```bash
   DEBUG=* alice
   ```

3. **Collect diagnostic info**:
   ```bash
   node --version
   npm --version
   alice --version  # Future feature
   
   # Platform
   echo $PLATFORM  # Unix
   echo %OS%       # Windows
   ```

4. **File a bug report**:
   - Go to: https://github.com/AndersHsueh/Alice/issues/new
   - Include:
     - Error message (full text)
     - Your config (remove API key!)
     - Steps to reproduce
     - System info

---

## See Also

- [FAQ](FAQ) - Common questions
- [Configuration](Configuration) - Config file reference
- [Installation](Installation) - Setup guide
- [GitHub Issues](https://github.com/AndersHsueh/Alice/issues) - Known issues
