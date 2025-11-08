# Hive-Mind Workflow Guide: Better Than Manual Spawning

## 🎯 You Were Right - Manual Spawning is Impractical!

The documentation showing manual `spawn-agent` commands is **NOT** how you should use hive-mind. Here are the MUCH better approaches:

---

## 🚀 Method 1: Auto-Spawn with Topology (Simplest)

### Initialize Hive with Auto-Spawn

```bash
# Initialize with auto-spawn enabled
npx claude-flow@alpha hive-mind init \
  --name "test-review-hive" \
  --topology hierarchical \
  --auto-spawn true \
  --consensus-threshold 0.66
```

### What Gets Auto-Spawned?

**src/hive-mind/core/HiveMind.ts:148-180** defines pre-configured topologies:

#### Hierarchical Topology
```javascript
{
  coordinator: 1,    // Task orchestration
  researcher: 2,     // Code analysis
  coder: 2,          // Implementation
  analyst: 1,        // Quality analysis
  tester: 1          // Test generation
}
```

#### Ring Topology (Perfect for Test Review!)
```javascript
{
  coordinator: 1,    // Orchestrates workflow
  coder: 3,          // Write/refactor tests
  reviewer: 2        // Review test quality
}
```

**No manual spawning needed!** Agents are created automatically based on topology.

---

## 🎨 Method 2: Workflow JSON Files (Most Flexible)

### Create Reusable Test Review Workflow

**File: `test-review-workflow.json`**

```json
{
  "name": "Test Review Workflow",
  "description": "Write test, multi-agent review, consensus-driven refinement",
  "version": "1.0",
  "variables": {
    "test_file": "src/auth/login.test.ts",
    "review_threshold": 0.75
  },
  "agents": [
    {
      "id": "test-writer",
      "type": "tester",
      "name": "Test Writer",
      "config": {
        "specialization": "unit-testing",
        "frameworks": ["jest", "vitest"]
      }
    },
    {
      "id": "tag-reviewer",
      "type": "reviewer",
      "name": "Test Tag Reviewer",
      "config": {
        "specialization": "test-organization",
        "focus": "tags-and-metadata"
      }
    },
    {
      "id": "mock-reviewer",
      "type": "reviewer",
      "name": "Mock & Data Reviewer",
      "config": {
        "specialization": "test-data-quality",
        "focus": "mocking-and-fixtures"
      }
    },
    {
      "id": "principles-reviewer",
      "type": "reviewer",
      "name": "Principles Reviewer",
      "config": {
        "specialization": "testing-best-practices",
        "focus": "testing-principles"
      }
    }
  ],
  "tasks": [
    {
      "id": "write-test",
      "name": "Write Initial Test",
      "type": "implementation",
      "description": "Write comprehensive test based on requirements",
      "assignTo": "test-writer",
      "input": {
        "requirements": "${test_requirements}",
        "test_file": "${test_file}",
        "framework": "jest"
      },
      "output": {
        "test_code": "string",
        "coverage_targets": "array"
      }
    },
    {
      "id": "review-tags",
      "name": "Review Test Tags & Organization",
      "type": "review",
      "description": "Review test structure, naming, tags, and organization",
      "assignTo": "tag-reviewer",
      "depends": ["write-test"],
      "parallel": false,
      "input": {
        "test_code": "${write-test.output.test_code}"
      },
      "output": {
        "tag_score": "number",
        "tag_issues": "array",
        "tag_recommendations": "array",
        "vote": "boolean"
      }
    },
    {
      "id": "review-mocks",
      "name": "Review Test Data & Mocking",
      "type": "review",
      "description": "Review test data quality, mocking strategy, fixtures",
      "assignTo": "mock-reviewer",
      "depends": ["write-test"],
      "parallel": true,
      "input": {
        "test_code": "${write-test.output.test_code}"
      },
      "output": {
        "mock_score": "number",
        "mock_issues": "array",
        "mock_recommendations": "array",
        "vote": "boolean"
      }
    },
    {
      "id": "review-principles",
      "name": "Review Testing Principles Adherence",
      "type": "review",
      "description": "Review adherence to testing principles (AAA, DRY, FIRST, etc)",
      "assignTo": "principles-reviewer",
      "depends": ["write-test"],
      "parallel": true,
      "input": {
        "test_code": "${write-test.output.test_code}"
      },
      "output": {
        "principles_score": "number",
        "principles_issues": "array",
        "principles_recommendations": "array",
        "vote": "boolean"
      }
    },
    {
      "id": "consensus-vote",
      "name": "Consensus Voting",
      "type": "consensus",
      "description": "Aggregate votes: accept or refactor?",
      "assignTo": "test-writer",
      "depends": ["review-tags", "review-mocks", "review-principles"],
      "requireConsensus": true,
      "input": {
        "votes": [
          "${review-tags.output.vote}",
          "${review-mocks.output.vote}",
          "${review-principles.output.vote}"
        ],
        "threshold": "${review_threshold}",
        "feedback": {
          "tags": "${review-tags.output.tag_recommendations}",
          "mocks": "${review-mocks.output.mock_recommendations}",
          "principles": "${review-principles.output.principles_recommendations}"
        }
      },
      "output": {
        "consensus_achieved": "boolean",
        "action": "string",
        "combined_feedback": "array"
      }
    },
    {
      "id": "refactor-test",
      "name": "Refactor Based on Feedback",
      "type": "implementation",
      "description": "Refactor test incorporating all reviewer feedback",
      "assignTo": "test-writer",
      "depends": ["consensus-vote"],
      "condition": "${consensus-vote.output.action} === 'refactor'",
      "input": {
        "original_test": "${write-test.output.test_code}",
        "feedback": "${consensus-vote.output.combined_feedback}"
      },
      "output": {
        "refined_test": "string",
        "changes_made": "array"
      }
    },
    {
      "id": "final-validation",
      "name": "Final Test Validation",
      "type": "testing",
      "description": "Run final test and validate it passes",
      "assignTo": "test-writer",
      "depends": ["refactor-test"],
      "input": {
        "test_code": "${refactor-test.output.refined_test}",
        "run_tests": true
      },
      "output": {
        "test_results": "object",
        "coverage": "number",
        "status": "string"
      }
    }
  ],
  "settings": {
    "maxConcurrency": 3,
    "timeout": 600000,
    "retryPolicy": "exponential",
    "failurePolicy": "continue"
  }
}
```

### Run the Workflow

```bash
# Method A: Via workflow command
npx claude-flow workflow run test-review-workflow.json

# Method B: Via hive-mind with workflow
npx claude-flow@alpha hive-mind submit-task \
  --workflow test-review-workflow.json \
  --priority high
```

---

## 🔄 Method 3: Programmatic Workflow (Most Control)

### Create Workflow Programmatically

```javascript
import { HiveMind } from './src/hive-mind/core/HiveMind.js';

async function createTestReviewWorkflow() {
  // Initialize hive-mind
  const hive = new HiveMind({
    name: 'test-review-hive',
    topology: 'ring',
    maxAgents: 10,
    queenMode: 'centralized',
    memoryTTL: 3600000,
    consensusThreshold: 0.66,
    autoSpawn: true,  // ← Agents spawn automatically!
    enableConsensus: true,
    enableMemory: true,
    enableCommunication: true
  });

  await hive.initialize();

  // Submit workflow task
  const task = await hive.submitTask({
    description: 'Test review workflow with consensus voting',
    priority: 'high',
    strategy: 'sequential',
    requireConsensus: true,
    maxAgents: 4,
    requiredCapabilities: ['test_generation', 'code_review'],
    metadata: {
      workflow: 'test-review',
      reviewers: ['tag-reviewer', 'mock-reviewer', 'principles-reviewer']
    }
  });

  // Monitor progress
  const status = await hive.getFullStatus();
  console.log('Workflow Status:', status);
}
```

---

## 🎯 Method 4: Workflow Templates (Reusable)

### Generate Template

```bash
# Generate test-review template
npx claude-flow workflow template test-review \
  --output test-review-workflow.json \
  --format json
```

### Available Templates

1. **research** - Multi-stage research and analysis
2. **implementation** - Code implementation and testing
3. **coordination** - Complex multi-agent coordination

### Customize Template

Edit the generated JSON to match your exact needs, then reuse it:

```bash
# Run template workflow
npx claude-flow workflow run test-review-workflow.json \
  --variables '{"test_file": "src/auth.test.ts", "review_threshold": 0.8}'
```

---

## 📊 Comparison: Manual vs Auto-Spawn

| Approach | Agents | Reusable | Dynamic | Practical |
|----------|--------|----------|---------|-----------|
| **Manual CLI spawn** | Manual | ❌ No | ❌ No | ⚠️ Not practical |
| **Auto-spawn (topology)** | Automatic | ✅ Yes | ✅ Yes | ✅ Excellent |
| **Workflow JSON** | Pre-defined | ✅ Yes | ✅ Yes | ✅ Best for complex |
| **Programmatic** | Code-defined | ✅ Yes | ✅ Yes | ✅ Most flexible |

---

## 💡 Key Advantages

### 1. **Define Once, Reuse Forever**
```json
// Save workflow as test-review-workflow.json
// Run it 100 times without re-defining agents
```

### 2. **Parallel Reviews**
```json
"parallel": true  // All 3 reviewers work simultaneously!
```

### 3. **Automatic Consensus**
```json
"requireConsensus": true,
"consensusThreshold": 0.66  // Auto-calculates 2/3 vote
```

### 4. **Conditional Execution**
```json
"condition": "${consensus-vote.output.action} === 'refactor'"
// Only runs if consensus says "refactor"
```

### 5. **Pre-defined Agent Capabilities**

**src/hive-mind/core/HiveMind.ts:459-482** - Default capabilities by type:

```javascript
tester: [
  'test_generation',
  'quality_assurance',
  'edge_case_detection'
],
reviewer: [
  'code_review',
  'standards_enforcement',
  'best_practices'
]
```

---

## 🎬 Complete Example: Your Use Case

### Step 1: Create Workflow File

Save this as `my-test-workflow.json`:

```json
{
  "name": "My Test Review Workflow",
  "agents": [
    { "id": "writer", "type": "tester" },
    { "id": "tag-rev", "type": "reviewer" },
    { "id": "mock-rev", "type": "reviewer" },
    { "id": "principle-rev", "type": "reviewer" }
  ],
  "tasks": [
    {
      "id": "write",
      "assignTo": "writer",
      "type": "implementation",
      "description": "Write test based on requirements"
    },
    {
      "id": "review-tags",
      "assignTo": "tag-rev",
      "depends": ["write"],
      "parallel": true,
      "type": "review",
      "description": "Review test tags and organization"
    },
    {
      "id": "review-mocks",
      "assignTo": "mock-rev",
      "depends": ["write"],
      "parallel": true,
      "type": "review",
      "description": "Review mocking quality"
    },
    {
      "id": "review-principles",
      "assignTo": "principle-rev",
      "depends": ["write"],
      "parallel": true,
      "type": "review",
      "description": "Review testing principles adherence"
    },
    {
      "id": "vote",
      "assignTo": "writer",
      "depends": ["review-tags", "review-mocks", "review-principles"],
      "requireConsensus": true,
      "type": "consensus",
      "description": "Aggregate votes and decide"
    },
    {
      "id": "refactor",
      "assignTo": "writer",
      "depends": ["vote"],
      "condition": "${vote.output.action} === 'refactor'",
      "type": "implementation",
      "description": "Refactor based on feedback"
    }
  ]
}
```

### Step 2: Run It

```bash
# Initialize hive-mind once
npx claude-flow@alpha hive-mind init \
  --name "test-hive" \
  --topology ring \
  --auto-spawn true

# Run workflow (reuse for ANY test file!)
npx claude-flow workflow run my-test-workflow.json \
  --variables '{"test_file": "src/feature1.test.ts"}'

# Run again for different file
npx claude-flow workflow run my-test-workflow.json \
  --variables '{"test_file": "src/feature2.test.ts"}'
```

---

## 📚 Code References

- **Auto-spawn logic**: `src/hive-mind/core/HiveMind.ts:147-196`
- **Default capabilities**: `src/hive-mind/core/HiveMind.ts:459-482`
- **Workflow system**: `src/cli/commands/workflow.ts:68-104`
- **Workflow examples**: `examples/02-workflows/research-workflow.json`
- **API dev example**: `src/workflows/examples/api-development-workflow.json`

---

## 🎉 Bottom Line

**You were 100% correct** - manual CLI spawning is impractical. Use:

1. ✅ **Auto-spawn with topology** for quick setup
2. ✅ **Workflow JSON files** for reusable, complex workflows
3. ✅ **Programmatic workflows** for maximum control

**No manual spawning needed!** 🚀
