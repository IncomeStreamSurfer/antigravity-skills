---
name: openai-agents-sdk
description: Master the OpenAI Agents SDK (TypeScript). Use when building multi-agent systems, voice agents, or complex agentic workflows with hosted tools, local interfaces, and MCP.
---

# OpenAI Agents SDK (TypeScript)

Detailed instructions and patterns for the OpenAI Agents SDK.

## Core Primitives

### Basic Agent & Run
```typescript
import { Agent, run } from '@openai/agents';

const agent = new Agent({
  name: 'Assistant',
  instructions: 'You are a helpful assistant.',
});

const result = await run(agent, 'Help me with a task.');
```

### Model Selection
```typescript
const agent = new Agent({
  name: 'Analyst',
  model: 'gpt-4o', // Model name
  modelSettings: { reasoning: { effort: 'high' } }
});
```

## Tool Categories

### 1. Hosted OpenAI Tools
These run on OpenAI servers via the Responses API.
```typescript
import { Agent, webSearchTool, fileSearchTool, imageGenerationTool, codeInterpreterTool } from '@openai/agents';

const agent = new Agent({
  name: 'Power Agent',
  tools: [
    webSearchTool(),
    fileSearchTool('VECTOR_STORE_ID'),
    codeInterpreterTool(),
    imageGenerationTool()
  ],
});
```

### 2. Local Built-in Tools
These run in your environment and require interface implementations.
```typescript
import { Agent, computerTool, shellTool, applyPatchTool, Computer, Shell, Editor } from '@openai/agents';

const computer: Computer = {
  environment: 'browser',
  dimensions: [1024, 768],
  screenshot: async () => '',
  click: async () => {},
  // ... implement click, type, scroll, wait, move, etc.
};

const agent = new Agent({
  tools: [
    computerTool({ computer }),
    shellTool({ shell: myShellImpl, needsApproval: true }),
    applyPatchTool({ editor: myEditorImpl, needsApproval: true })
  ],
});
```

### 3. Function Tools
Wrap any TypeScript function with Zod validation.
```typescript
import { tool } from '@openai/agents';
import { z } from 'zod';

const getWeather = tool({
  name: 'get_weather',
  description: 'Get weather for a city',
  parameters: z.object({ city: z.string() }),
  async execute({ city }, runCtx) {
    return `The weather in ${city} is 72°F.`;
  },
});
```

### 4. Agents as Tools
Expose an agent as a tool for another agent.
```typescript
const billingTool = billingAgent.asTool({
  toolName: 'billing_agent',
  onStream: (event) => console.log(event.event.type), // Optional streaming
});

const orchestrator = new Agent({ tools: [billingTool] });
```

### 5. Codex Tool (Experimental)
```typescript
import { codexTool } from '@openai/agents-extensions/experimental/codex';

const agent = new Agent({
  tools: [codexTool({ sandboxMode: 'workspace-write', workingDirectory: './' })],
});
```

## Advanced Patterns

### Handoffs & Orchestration
```typescript
import { Agent, handoff } from '@openai/agents';

const specialist = new Agent({ name: 'FinanceExpert' });
const triage = Agent.create({
  handoffs: [handoff(specialist, { toolNameOverride: 'call_specialist' })],
});
```

### Human in the Loop (HITL)
```typescript
let result = await run(agent, input);
if (result.interruptions?.length) {
  // result.state.approve(interruption) or .reject(interruption)
  result = await run(agent, result.state);
}
```

## Best Practices
- **Persistence**: Use `OpenAIConversationsSession` for persistence.
- **Safety**: Apply `inputGuardrails` and `outputGuardrails`.
- **Logic**: Use `instructions: (runCtx) => ...` for dynamic prompts.
- **Deterministic UI**: Define `outputType: z.object({...})` for structured results.
