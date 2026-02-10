# Architecture

> 📖 **Languages**: English only | [中文翻译征集中](https://github.com/AndersHsueh/Alice/issues) | [日本語翻訳募集中](https://github.com/AndersHsueh/Alice/issues)

Technical architecture and design of ALICE.

## High-Level Overview

```
┌─────────────────────────────────────────────────────────┐
│                    User Terminal                        │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────▼────────────┐
        │    CLI Entry Point      │
        │    (index.ts)           │
        │  - Parse arguments      │
        │  - Load configuration   │
        │  - Initialize system    │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────────────────────────────┐
        │           UI Layer (ink/React)                  │
        │  ┌──────────────────────────────────────────┐   │
        │  │  App.tsx (Main Container)                │   │
        │  │  - State management                      │   │
        │  │  - Event handlers                        │   │
        │  │  - Component composition                 │   │
        │  └────┬──────────────────┬──────────────────┘   │
        │       │                  │                       │
        │  ┌────▼──────┐     ┌────▼─────────┐            │
        │  │ ChatArea  │     │  InputBox    │            │
        │  │ - Display │     │  - useInput  │            │
        │  │ - Messages│     │  - History   │            │
        │  └───────────┘     └──────────────┘            │
        │                                                 │
        │  ┌─────────────────┐   ┌────────────────────┐ │
        │  │ ToolCallStatus  │   │ DangerousCommand   │ │
        │  │ - Live status   │   │ - Confirmation     │ │
        │  └─────────────────┘   └────────────────────┘ │
        └────────────┬────────────────────────────────────┘
                     │
        ┌────────────▼────────────────────────────────────┐
        │          Core Logic Layer                       │
        │  ┌──────────────────────────────────────────┐   │
        │  │  LLMClient                               │   │
        │  │  - Conversation management               │   │
        │  │  - Tool calling loop                     │   │
        │  │  - Message formatting                    │   │
        │  └────┬─────────────────────────────────────┘   │
        │       │                                          │
        │  ┌────▼─────────────────────────────────────┐   │
        │  │  Providers (BaseProvider interface)      │   │
        │  │  ├─ OpenAICompatibleProvider             │   │
        │  │  │   - chatWithTools()                   │   │
        │  │  │   - chatStreamWithTools()             │   │
        │  │  │   - buildMessages()                   │   │
        │  │  └─ Future: AnthropicProvider, etc.      │   │
        │  └──────────────────────────────────────────┘   │
        │                                                  │
        │  ┌───────────────────────────────────────────┐  │
        │  │  SessionManager                           │  │
        │  │  - Message history                        │  │
        │  │  - Context window management              │  │
        │  └───────────────────────────────────────────┘  │
        └────────────┬─────────────────────────────────────┘
                     │
        ┌────────────▼─────────────────────────────────────┐
        │          Tool System Layer                       │
        │  ┌───────────────────────────────────────────┐   │
        │  │  ToolRegistry                             │   │
        │  │  - Register tools                         │   │
        │  │  - Validate with JSON Schema (ajv)        │   │
        │  │  - Convert to OpenAI format               │   │
        │  └────┬──────────────────────────────────────┘   │
        │       │                                           │
        │  ┌────▼──────────────────────────────────────┐   │
        │  │  ToolExecutor                             │   │
        │  │  - Execute tools                          │   │
        │  │  - Dangerous command detection            │   │
        │  │  - Progress tracking                      │   │
        │  │  - Error handling                         │   │
        │  └────┬──────────────────────────────────────┘   │
        │       │                                           │
        │  ┌────▼──────────────────────────────────────┐   │
        │  │  Builtin Tools                            │   │
        │  │  ├─ readFile                              │   │
        │  │  ├─ listFiles                             │   │
        │  │  ├─ searchFiles                           │   │
        │  │  ├─ getCurrentDirectory                   │   │
        │  │  ├─ getGitInfo                            │   │
        │  │  ├─ getCurrentDateTime                    │   │
        │  │  └─ executeCommand                        │   │
        │  └───────────────────────────────────────────┘   │
        └──────────────────────────────────────────────────┘
                     │
        ┌────────────▼─────────────────────────────────────┐
        │          External Systems                        │
        │  ┌─────────────┐  ┌──────────┐  ┌───────────┐   │
        │  │ File System │  │   Git    │  │   Shell   │   │
        │  └─────────────┘  └──────────┘  └───────────┘   │
        │                                                   │
        │  ┌───────────────────────────────────────────┐   │
        │  │        LLM Backend                        │   │
        │  │  - LM Studio (local)                      │   │
        │  │  - OpenAI API (cloud)                     │   │
        │  │  - Ollama (local)                         │   │
        │  └───────────────────────────────────────────┘   │
        └───────────────────────────────────────────────────┘
```

---

## Component Details

### 1. CLI Entry Point

**File**: `src/index.ts`

**Responsibilities**:
- Parse command-line arguments
- Load configuration from `~/.alice/settings.jsonc`
- Initialize banner
- Start ink app

**Flow**:
```typescript
1. Parse args (--no-banner, etc.)
2. Load config from ~/.alice/settings.jsonc
3. Validate config
4. Display banner (if enabled)
5. Render <App /> with ink
```

---

### 2. UI Layer (ink/React)

Built with **ink** - React for CLI interfaces.

#### App.tsx (Main Container)

**State**:
```typescript
{
  messages: Message[],           // Conversation history
  input: string,                 // Current input
  isLoading: boolean,            // Waiting for LLM
  toolRecords: ToolRecord[],     // Tool execution status
  streamingContent: string,      // LLM response stream
  confirmDialog: {               // Dangerous command confirmation
    visible: boolean,
    command: string,
    resolve: (confirmed: boolean) => void
  }
}
```

**Key Methods**:
- `handleSubmit()` - Process user input
- `handleConfirm()` - Confirm dangerous commands
- `setupToolSystem()` - Register tools

#### Components

**ChatArea** - Display conversation
- Renders message list
- Shows user and assistant messages
- Displays streaming content

**InputBox** - User input
- `useInput` hook for keyboard
- Command history (↑/↓)
- Multiline support

**ToolCallStatus** - Live tool execution status
- Shows which tool is running
- Progress bar
- Success/error indicators

**DangerousCommandConfirm** - Safety dialog
- Shows command to confirm
- Y/N input
- Risk warning

---

### 3. Core Logic Layer

#### LLMClient

**File**: `src/core/llm.ts`

**Responsibilities**:
- Manage conversation flow
- Tool calling loop
- Message formatting
- Provider abstraction

**Key Methods**:

```typescript
class LLMClient {
  // Enable tools
  enableTools(registry: ToolRegistry, executor: ToolExecutor): void;
  
  // Set confirmation handler
  setConfirmHandler(handler: ConfirmHandler): void;
  
  // Chat with tools (non-streaming)
  async chatWithTools(
    messages: Message[],
    maxIterations?: number
  ): Promise<Message>;
  
  // Chat with tools (streaming)
  async *chatStreamWithTools(
    messages: Message[],
    maxIterations?: number
  ): AsyncGenerator<string, Message, unknown>;
}
```

**Tool Calling Loop**:
```typescript
while (iteration < maxIterations) {
  // 1. Send messages + tool definitions to LLM
  const response = await provider.chatWithTools(messages, tools);
  
  // 2. Check response type
  if (response.content) {
    // Text response - done!
    return response;
  }
  
  if (response.tool_calls) {
    // 3. Execute tools
    for (const toolCall of response.tool_calls) {
      const result = await executor.execute(
        toolCall.id,
        toolCall.function.name,
        toolCall.function.arguments
      );
      
      // 4. Add tool result to conversation
      messages.push({
        role: 'tool',
        tool_call_id: toolCall.id,
        name: toolCall.function.name,
        content: JSON.stringify(result)
      });
    }
    
    // 5. Continue loop
    iteration++;
    continue;
  }
  
  // No content and no tool_calls - error
  throw new Error('Invalid response');
}

// Max iterations exceeded
throw new Error('Too many tool calls');
```

#### Providers

**BaseProvider** - Abstract interface

```typescript
abstract class BaseProvider {
  abstract chatWithTools(
    messages: Message[],
    tools: OpenAIFunction[]
  ): Promise<ChatResponse>;
  
  abstract chatStreamWithTools(
    messages: Message[],
    tools: OpenAIFunction[]
  ): AsyncGenerator<ChatResponse, void, unknown>;
}
```

**OpenAICompatibleProvider** - Implementation

Key features:
- Converts ALICE messages to OpenAI format
- Handles streaming tool_calls (incremental)
- Accumulates partial tool_calls by index
- Supports both streaming and non-streaming

**Message Format Conversion**:
```typescript
buildMessages(messages: Message[]): OpenAIMessage[] {
  return messages.map(msg => {
    if (msg.role === 'tool') {
      // Tool result format
      return {
        role: 'tool',
        tool_call_id: msg.tool_call_id,
        content: msg.content
      };
    }
    
    if (msg.role === 'assistant' && msg.tool_calls) {
      // Assistant with tool calls
      return {
        role: 'assistant',
        content: null,  // Must be null when tool_calls present
        tool_calls: msg.tool_calls
      };
    }
    
    // Regular message
    return {
      role: msg.role,
      content: msg.content
    };
  });
}
```

---

### 4. Tool System Layer

#### ToolRegistry

**File**: `src/tools/registry.ts`

**Responsibilities**:
- Register tools
- Validate tool definitions
- Validate parameters (JSON Schema with ajv)
- Convert to OpenAI function format

**Key Methods**:

```typescript
class ToolRegistry {
  // Register a tool
  register(tool: AliceTool): void;
  
  // Get all tools as OpenAI functions
  getOpenAIFunctions(): OpenAIFunction[];
  
  // Get tool by name
  getTool(name: string): AliceTool | undefined;
  
  // Validate parameters
  validateParameters(toolName: string, params: any): boolean;
}
```

**OpenAI Function Format**:
```typescript
{
  type: "function",
  function: {
    name: "readFile",
    description: "Read the contents of a file",
    parameters: {
      type: "object",
      properties: {
        path: {
          type: "string",
          description: "File path"
        }
      },
      required: ["path"]
    }
  }
}
```

#### ToolExecutor

**File**: `src/tools/executor.ts`

**Responsibilities**:
- Execute tools
- Track progress
- Detect dangerous commands
- Request confirmation
- Error handling

**Key Methods**:

```typescript
class ToolExecutor {
  // Set confirmation handler
  setConfirmHandler(handler: ConfirmHandler): void;
  
  // Execute tool
  async execute(
    toolCallId: string,
    toolName: string,
    params: any,
    signal?: AbortSignal
  ): Promise<ToolResult>;
  
  // Check if command is dangerous
  private isDangerous(command: string): boolean;
  
  // Update UI with progress
  private updateProgress(
    toolCallId: string,
    status: string,
    progress?: number
  ): void;
}
```

**Dangerous Command Detection**:
```typescript
const DANGEROUS_PATTERNS = [
  /rm\s+-rf/i,
  /del\s+\/[sf]/i,
  /format\s+[a-z]:/i,
  /mkfs/i,
  /dd\s+if=/i,
  /shutdown/i,
  /reboot/i,
  /:(){:|:&};:/  // Fork bomb
];
```

#### Builtin Tools

Each tool implements `AliceTool` interface:

```typescript
interface AliceTool {
  name: string;
  label: string;
  description: string;
  parameters: TSchema;  // TypeBox schema
  execute(
    toolCallId: string,
    params: any,
    signal: AbortSignal,
    onUpdate?: (partial: ToolResult) => void
  ): Promise<ToolResult>;
}
```

**Tools**:
1. **readFile** - Read file with encoding support
2. **listFiles** - List directory with optional details
3. **searchFiles** - Glob pattern search
4. **getCurrentDirectory** - Get CWD + platform info
5. **getGitInfo** - Git status, branches, commits
6. **getCurrentDateTime** - Time with timezone
7. **executeCommand** - Shell command execution

---

## Data Flow

### Conversation Flow

```
1. User types message
   │
   ▼
2. InputBox captures input (useInput)
   │
   ▼
3. App.handleSubmit()
   │
   ├─→ Add user message to state
   │
   └─→ Call LLMClient.chatStreamWithTools()
        │
        ▼
4. LLMClient starts tool calling loop
   │
   ├─→ iteration = 0
   │
   └─→ while (iteration < 5):
        │
        ├─→ Send messages + tools to provider
        │
        ├─→ Receive response:
        │   │
        │   ├─→ [Text] Yield chunks, return
        │   │
        │   └─→ [Tool calls]
        │       │
        │       ├─→ Execute each tool
        │       │   │
        │       │   ├─→ ToolExecutor.execute()
        │       │   │   │
        │       │   │   ├─→ Check dangerous
        │       │   │   │   │
        │       │   │   │   └─→ [If dangerous] Request confirmation
        │       │   │   │       │
        │       │   │   │       ├─→ Show DangerousCommandConfirm
        │       │   │   │       │
        │       │   │   │       └─→ Wait for user Y/N
        │       │   │   │
        │       │   │   ├─→ Execute tool.execute()
        │       │   │   │   │
        │       │   │   │   └─→ Update ToolCallStatus
        │       │   │   │
        │       │   │   └─→ Return ToolResult
        │       │   │
        │       │   └─→ Add tool message to history
        │       │
        │       └─→ iteration++, continue loop
        │
        └─→ Max iterations? Throw error
   │
   ▼
5. Stream response chunks
   │
   ├─→ Update streamingContent state
   │
   └─→ ChatArea renders live
   │
   ▼
6. Complete
   │
   └─→ Add assistant message to history
```

### Tool Execution Flow

```
ToolExecutor.execute(toolCallId, toolName, params)
  │
  ├─→ 1. Get tool from registry
  │      ToolRegistry.getTool(toolName)
  │      ├─→ Found? Continue
  │      └─→ Not found? Error
  │
  ├─→ 2. Validate parameters
  │      ToolRegistry.validateParameters(toolName, params)
  │      ├─→ Valid? Continue
  │      └─→ Invalid? Error
  │
  ├─→ 3. Check if dangerous (executeCommand only)
  │      isDangerous(params.command)
  │      ├─→ No? Continue to step 4
  │      └─→ Yes? Request confirmation
  │           │
  │           ├─→ Call confirmHandler(command)
  │           │   │
  │           │   ├─→ UI shows DangerousCommandConfirm
  │           │   │
  │           │   └─→ Wait for user input
  │           │
  │           ├─→ User confirms (Y)? Continue to step 4
  │           └─→ User cancels (N)? Return error
  │
  ├─→ 4. Execute tool
  │      const signal = new AbortController().signal;
  │      
  │      await tool.execute(
  │        toolCallId,
  │        params,
  │        signal,
  │        onUpdate: (partial) => {
  │          // Update UI with progress
  │          updateToolRecord(toolCallId, partial);
  │        }
  │      )
  │
  └─→ 5. Return ToolResult
       { success: true/false, data: ..., error: ... }
```

---

## Type System

### Core Types

```typescript
// Message (conversation)
interface Message {
  role: 'user' | 'assistant' | 'system' | 'tool';
  content: string;
  tool_calls?: ToolCall[];      // Assistant with tools
  tool_call_id?: string;        // Tool result
  name?: string;                // Tool name
}

// Tool Call (from LLM)
interface ToolCall {
  id: string;
  type: 'function';
  function: {
    name: string;
    arguments: string;  // JSON string
  };
}

// Tool Result (to LLM)
interface ToolResult {
  success: boolean;
  data?: any;
  error?: string;
  progress?: number;    // 0-100
  status?: string;      // Human-readable
}

// Config
interface Config {
  workspace: string;
  llm: {
    model: string;
    baseURL: string;
    apiKey: string;
    temperature: number;
    maxTokens: number;
  };
  dangerous_cmd: boolean;
}
```

---

## Configuration

**File**: `~/.alice/settings.jsonc`

**Loading**: On startup via `src/utils/config.ts`

**Validation**: Schema validation with defaults

**Hot Reload**: Not supported (restart required)

---

## Error Handling

### Strategy

1. **User-facing errors** - Show friendly messages
2. **Development errors** - Throw with stack trace
3. **Network errors** - Retry with exponential backoff
4. **Tool errors** - Return in ToolResult, don't throw

### Example

```typescript
try {
  const result = await tool.execute(...);
  return result;
} catch (error) {
  // Don't throw - return error in ToolResult
  return {
    success: false,
    error: error instanceof Error ? error.message : String(error)
  };
}
```

---

## Performance Considerations

### Bottlenecks

1. **LLM API latency** - 2-5 seconds per request
2. **Streaming overhead** - Minimal (~100ms)
3. **Tool execution** - Varies (file I/O, Git, etc.)

### Optimizations

- **Streaming** - Show partial responses immediately
- **Parallel tools** - Future enhancement
- **Caching** - Not yet implemented

---

## Security

### Dangerous Command Protection

- Pattern-based detection
- User confirmation required
- Configurable (`dangerous_cmd` setting)

### API Key Storage

- Stored in plaintext in config
- Environment variable support
- Future: System keychain integration

---

## Future Enhancements

### Planned Features

1. **Session Persistence** - Save conversation history
2. **Custom Tools** - Plugin system
3. **Tool Caching** - Cache tool results
4. **Parallel Execution** - Run multiple tools simultaneously
5. **Streaming Tools** - Stream tool output in real-time
6. **Better Error Handling** - Retry failed tools
7. **Tool Timeouts** - Configurable per tool
8. **Telemetry** - Anonymous usage stats (opt-in)

---

## See Also

- [Development Guide](Development-Guide) - Contribute to ALICE
- [Tool System](Tool-System) - How tools work
- [Configuration](Configuration) - Config options
