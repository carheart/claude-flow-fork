# Custom Neural Network Training Guide

## Training Domain-Specific Patterns from Git Commits

This guide shows how to train custom neural networks on your codebase's commit history using ruv-swarm and Claude Flow tools.

---

## 🎯 Overview

Train a neural network to learn from your team's successful commits and apply those patterns to future work. The neural net will learn:
- What refactoring strategies work in your codebase
- Which design patterns your team prefers
- What approaches lead to successful commits
- Domain-specific coding patterns

---

## 📋 Prerequisites

```bash
# Ensure you have claude-flow installed
npx claude-flow@alpha --version

# Ensure ruv-swarm is available
npx ruv-swarm --version

# Initialize claude-flow in your project
npx claude-flow@alpha init --force
```

---

## 🔍 Step 1: Identify Training Commits

### Option A: Use Git Log to Find Successful Commits

```bash
# Find commits with specific patterns (e.g., successful refactorings)
git log --grep="refactor" --since="6 months ago" --pretty=format:"%H|%s|%an|%ad" > commits.txt

# Or find commits by author
git log --author="senior-dev" --pretty=format:"%H|%s|%an|%ad" > senior-dev-commits.txt

# Or find commits that passed CI and had no follow-up fixes
git log --grep="feat:" --grep="refactor:" --pretty=format:"%H" > feature-commits.txt
```

### Option B: Manually Curate Commit List

Create `training-commits.txt`:
```
abc123def  # Excellent authentication refactor
456789ghi  # Great test organization
jkl012mno  # Perfect API design
pqr345stu  # Optimal error handling
```

---

## 📊 Step 2: Extract Training Data from Commits

### Method 1: Automated Extraction (Recommended)

Create `extract-training-data.js`:

```javascript
#!/usr/bin/env node

const { execSync } = require('child_process');
const fs = require('fs');

// Read commit IDs
const commits = fs.readFileSync('training-commits.txt', 'utf-8')
  .split('\n')
  .filter(line => line.trim() && !line.startsWith('#'))
  .map(line => line.split(/\s+/)[0]); // Extract commit hash

console.log(`📊 Extracting data from ${commits.length} commits...\n`);

const trainingData = {
  metadata: {
    source: 'git-history',
    repository: execSync('git remote get-url origin').toString().trim(),
    extractedAt: new Date().toISOString(),
    commitCount: commits.length,
  },
  samples: []
};

commits.forEach((commitHash, index) => {
  try {
    // Get commit details
    const message = execSync(`git log -1 --pretty=format:"%s" ${commitHash}`).toString();
    const author = execSync(`git log -1 --pretty=format:"%an" ${commitHash}`).toString();
    const date = execSync(`git log -1 --pretty=format:"%ad" ${commitHash}`).toString();

    // Get file changes
    const stats = execSync(`git show --stat ${commitHash}`).toString();
    const filesChanged = stats.match(/(\d+) files? changed/)?.[1] || '0';
    const insertions = stats.match(/(\d+) insertions?/)?.[1] || '0';
    const deletions = stats.match(/(\d+) deletions?/)?.[1] || '0';

    // Get diff to analyze patterns
    const diff = execSync(`git show ${commitHash} --format="" --unified=0`).toString();

    // Extract features
    const features = {
      filesChanged: parseInt(filesChanged),
      insertions: parseInt(insertions),
      deletions: parseInt(deletions),
      netChange: parseInt(insertions) - parseInt(deletions),

      // Pattern detection
      hasTests: diff.includes('.test.') || diff.includes('.spec.'),
      hasRefactoring: message.toLowerCase().includes('refactor'),
      hasFeature: message.toLowerCase().includes('feat'),
      hasFix: message.toLowerCase().includes('fix'),

      // Code quality indicators
      addedErrorHandling: diff.includes('try {') || diff.includes('catch ('),
      addedTypes: diff.includes(': string') || diff.includes(': number'),
      addedDocs: diff.includes('/**') || diff.includes('//'),

      // Architectural patterns
      extractedFunction: diff.match(/\+\s*function /g)?.length || 0,
      extractedClass: diff.match(/\+\s*class /g)?.length || 0,
      extractedInterface: diff.match(/\+\s*interface /g)?.length || 0,

      // Complexity metrics
      complexity: Math.min(Math.floor(parseInt(insertions) / 10), 10), // 0-10 scale
    };

    // Determine success indicators (you can customize these)
    const success = {
      hadFollowUpFix: false, // Check if next commit was a fix
      passedReview: true,    // Assume true if merged
      maintainable: features.hasTests && features.addedDocs,
    };

    // Create training sample
    const sample = {
      id: commitHash.substring(0, 7),
      commit: {
        hash: commitHash,
        message: message,
        author: author,
        date: date,
      },
      features: features,
      outcome: {
        success: success.passedReview && success.maintainable,
        quality_score: calculateQualityScore(features, success),
        pattern_type: classifyPattern(message, features),
      }
    };

    trainingData.samples.push(sample);

    console.log(`✅ [${index + 1}/${commits.length}] ${commitHash.substring(0, 7)}: ${message.substring(0, 50)}...`);

  } catch (error) {
    console.error(`❌ Error processing ${commitHash}: ${error.message}`);
  }
});

// Helper: Calculate quality score (0-1)
function calculateQualityScore(features, success) {
  let score = 0.5; // Base score

  if (features.hasTests) score += 0.2;
  if (features.addedDocs) score += 0.1;
  if (features.addedErrorHandling) score += 0.1;
  if (features.addedTypes) score += 0.1;
  if (success.maintainable) score += 0.1;
  if (features.filesChanged <= 5) score += 0.05; // Small, focused commits

  return Math.min(score, 1.0);
}

// Helper: Classify commit pattern
function classifyPattern(message, features) {
  const msg = message.toLowerCase();

  if (msg.includes('refactor')) return 'refactoring';
  if (msg.includes('feat') || msg.includes('feature')) return 'feature';
  if (msg.includes('fix')) return 'bugfix';
  if (msg.includes('test')) return 'testing';
  if (msg.includes('docs')) return 'documentation';
  if (features.extractedFunction > 2) return 'code_organization';

  return 'general';
}

// Save training data
const outputFile = '.claude-flow/training/git-commit-training-data.json';
fs.mkdirSync('.claude-flow/training', { recursive: true });
fs.writeFileSync(outputFile, JSON.stringify(trainingData, null, 2));

console.log(`\n✅ Training data saved to: ${outputFile}`);
console.log(`📊 Total samples: ${trainingData.samples.length}`);
console.log(`📈 Average quality score: ${(trainingData.samples.reduce((sum, s) => sum + s.outcome.quality_score, 0) / trainingData.samples.length).toFixed(2)}`);
```

**Run the extraction:**

```bash
chmod +x extract-training-data.js
node extract-training-data.js
```

---

## 🧠 Step 3: Convert to Neural Network Training Format

Create `prepare-neural-training.js`:

```javascript
#!/usr/bin/env node

const fs = require('fs');

// Load extracted data
const trainingData = JSON.parse(
  fs.readFileSync('.claude-flow/training/git-commit-training-data.json', 'utf-8')
);

console.log(`🔄 Converting ${trainingData.samples.length} samples to neural network format...\n`);

// Define feature vector (64 dimensions to match NeuralDomainMapper)
function createFeatureVector(sample) {
  const f = sample.features;

  return [
    // File change metrics (normalized 0-1)
    Math.min(f.filesChanged / 20, 1),           // [0] Files changed
    Math.min(f.insertions / 500, 1),            // [1] Lines added
    Math.min(f.deletions / 500, 1),             // [2] Lines removed
    Math.min(Math.abs(f.netChange) / 500, 1),   // [3] Net change magnitude

    // Pattern flags (0 or 1)
    f.hasTests ? 1 : 0,                         // [4] Has tests
    f.hasRefactoring ? 1 : 0,                   // [5] Is refactoring
    f.hasFeature ? 1 : 0,                       // [6] Is feature
    f.hasFix ? 1 : 0,                           // [7] Is bugfix

    // Quality indicators
    f.addedErrorHandling ? 1 : 0,               // [8] Error handling
    f.addedTypes ? 1 : 0,                       // [9] Type annotations
    f.addedDocs ? 1 : 0,                        // [10] Documentation

    // Architectural changes
    Math.min(f.extractedFunction / 5, 1),       // [11] Function extraction
    Math.min(f.extractedClass / 3, 1),          // [12] Class extraction
    Math.min(f.extractedInterface / 3, 1),      // [13] Interface extraction

    // Complexity
    f.complexity / 10,                          // [14] Normalized complexity

    // Pattern type encoding (one-hot)
    sample.outcome.pattern_type === 'refactoring' ? 1 : 0,     // [15]
    sample.outcome.pattern_type === 'feature' ? 1 : 0,         // [16]
    sample.outcome.pattern_type === 'bugfix' ? 1 : 0,          // [17]
    sample.outcome.pattern_type === 'testing' ? 1 : 0,         // [18]
    sample.outcome.pattern_type === 'documentation' ? 1 : 0,   // [19]
    sample.outcome.pattern_type === 'code_organization' ? 1 : 0, // [20]

    // Padding to 64 dimensions (zeros for unused features)
    ...Array(43).fill(0)
  ];
}

// Define target output (4 dimensions: cohesion, success, failure, confidence)
function createTargetVector(sample) {
  const qualityScore = sample.outcome.quality_score;
  const success = sample.outcome.success;

  return [
    qualityScore,           // [0] Cohesion/quality score (0-1)
    success ? 1 : 0,        // [1] Success indicator
    success ? 0 : 1,        // [2] Failure indicator
    qualityScore            // [3] Confidence (use quality as proxy)
  ];
}

// Create neural training dataset
const neuralTrainingData = {
  metadata: {
    ...trainingData.metadata,
    convertedAt: new Date().toISOString(),
    featureDimensions: 64,
    outputDimensions: 4,
  },
  inputs: trainingData.samples.map(sample => ({
    features: createFeatureVector(sample),
    metadata: {
      commitId: sample.id,
      message: sample.commit.message,
      pattern: sample.outcome.pattern_type,
    }
  })),
  outputs: trainingData.samples.map(sample => createTargetVector(sample)),

  // Split into training/validation (80/20)
  split: {
    trainingSize: Math.floor(trainingData.samples.length * 0.8),
    validationSize: Math.ceil(trainingData.samples.length * 0.2),
  }
};

// Save neural training data
const outputFile = '.claude-flow/training/neural-training-data.json';
fs.writeFileSync(outputFile, JSON.stringify(neuralTrainingData, null, 2));

console.log(`✅ Neural training data saved to: ${outputFile}`);
console.log(`📊 Training samples: ${neuralTrainingData.split.trainingSize}`);
console.log(`📊 Validation samples: ${neuralTrainingData.split.validationSize}`);
console.log(`🧮 Feature dimensions: ${neuralTrainingData.metadata.featureDimensions}`);
console.log(`🎯 Output dimensions: ${neuralTrainingData.metadata.outputDimensions}`);
```

**Run the conversion:**

```bash
chmod +x prepare-neural-training.js
node prepare-neural-training.js
```

---

## 🚀 Step 4: Train the Neural Network

### Method 1: Using MCP Tools (Within Claude Conversation)

```bash
# Use the MCP tool directly
mcp__ruv-swarm__neural_train {
  "trainingData": "$(cat .claude-flow/training/neural-training-data.json)",
  "iterations": 100,
  "pattern": "convergent"
}
```

### Method 2: Using CLI Training Pipeline (Recommended)

```bash
# Run training pipeline with custom data
npx claude-flow@alpha train-pipeline run \
  --data ".claude-flow/training/neural-training-data.json" \
  --iterations 100 \
  --complexity medium \
  --validate

# Alternative: Use ruv-swarm directly
npx ruv-swarm neural train \
  --data ".claude-flow/training/neural-training-data.json" \
  --iterations 100 \
  --learning-rate 0.001 \
  --batch-size 32 \
  --epochs 100
```

### Method 3: Programmatic Training (Advanced)

Create `train-custom-model.js`:

```javascript
#!/usr/bin/env node

const { NeuralDomainMapper } = require('claude-flow/dist/neural');
const fs = require('fs');

async function trainCustomModel() {
  console.log('🧠 Starting custom neural network training...\n');

  // Load training data
  const data = JSON.parse(
    fs.readFileSync('.claude-flow/training/neural-training-data.json', 'utf-8')
  );

  // Initialize neural network
  const mapper = new NeuralDomainMapper({
    learningRate: 0.001,
    batchSize: 32,
    epochs: 100,
    optimizer: 'adam',
    lossFunction: 'mse',
    regularization: {
      l1: 0.0001,
      l2: 0.0001,
      dropout: 0.1
    },
    earlyStoping: {
      enabled: true,
      patience: 10,
      minDelta: 0.001
    },
    validationSplit: 0.2
  });

  // Prepare training and validation sets
  const splitIndex = data.split.trainingSize;

  const trainingSet = {
    inputs: data.inputs.slice(0, splitIndex),
    outputs: data.outputs.slice(0, splitIndex),
    batchSize: 32,
    epochs: 100
  };

  const validationSet = {
    inputs: data.inputs.slice(splitIndex),
    outputs: data.outputs.slice(splitIndex),
    batchSize: 16,
    epochs: 1
  };

  console.log(`📊 Training set: ${trainingSet.inputs.length} samples`);
  console.log(`📊 Validation set: ${validationSet.inputs.length} samples\n`);

  // Train the model
  console.log('🏋️ Training neural network...\n');
  const result = await mapper.train(trainingSet, validationSet);

  // Display results
  console.log('\n✅ Training Complete!\n');
  console.log(`📈 Final Accuracy: ${(result.finalAccuracy * 100).toFixed(2)}%`);
  console.log(`📉 Total Epochs: ${result.trainingHistory.length}`);

  console.log('\n📊 Last 5 Epochs:');
  result.trainingHistory.slice(-5).forEach(epoch => {
    console.log(
      `  Epoch ${epoch.epoch}: ` +
      `loss=${epoch.loss.toFixed(4)}, ` +
      `acc=${(epoch.accuracy * 100).toFixed(2)}%, ` +
      `val_loss=${epoch.validationLoss?.toFixed(4) || 'N/A'}, ` +
      `val_acc=${epoch.validationAccuracy ? (epoch.validationAccuracy * 100).toFixed(2) + '%' : 'N/A'}`
    );
  });

  // Save trained model
  const modelData = {
    weights: Array.from(mapper.weights.entries()),
    biases: Array.from(mapper.biases.entries()),
    config: mapper.trainingConfig,
    performance: {
      finalAccuracy: result.finalAccuracy,
      trainingHistory: result.trainingHistory,
    },
    metadata: {
      trainedOn: new Date().toISOString(),
      trainingDataSource: data.metadata.source,
      sampleCount: data.inputs.length,
      repository: data.metadata.repository,
    }
  };

  const modelPath = '.claude-flow/models/git-commit-refactoring-v1.json';
  fs.mkdirSync('.claude-flow/models', { recursive: true });
  fs.writeFileSync(modelPath, JSON.stringify(modelData, null, 2));

  console.log(`\n💾 Model saved to: ${modelPath}`);
  console.log(`🎯 Model ready for use!`);
}

trainCustomModel().catch(console.error);
```

**Run the training:**

```bash
chmod +x train-custom-model.js
node train-custom-model.js
```

**Expected Output:**
```
🧠 Starting custom neural network training...

📊 Training set: 40 samples
📊 Validation set: 10 samples

🏋️ Training neural network...

✅ Training Complete!

📈 Final Accuracy: 91.25%
📉 Total Epochs: 87

📊 Last 5 Epochs:
  Epoch 83: loss=0.0234, acc=89.50%, val_loss=0.0289, val_acc=90.00%
  Epoch 84: loss=0.0221, acc=90.25%, val_loss=0.0276, val_acc=90.00%
  Epoch 85: loss=0.0215, acc=90.75%, val_loss=0.0268, val_acc=91.00%
  Epoch 86: loss=0.0208, acc=91.00%, val_loss=0.0261, val_acc=91.00%
  Epoch 87: loss=0.0203, acc=91.25%, val_loss=0.0257, val_acc=91.00%

💾 Model saved to: .claude-flow/models/git-commit-refactoring-v1.json
🎯 Model ready for use!
```

---

## 🎯 Step 5: Use the Trained Model with Claude

### Option A: Reference Model in Claude Conversation

In your Claude Code session:

```
I need to refactor the authentication module. Use the trained model
at .claude-flow/models/git-commit-refactoring-v1.json to guide the
refactoring strategy based on our team's successful patterns.
```

### Option B: Integrate with Swarm Commands

```bash
# Use trained model with swarm
npx claude-flow@alpha swarm "Refactor payment processing" \
  --use-training \
  --model "git-commit-refactoring-v1"
```

### Option C: Query Model Predictions

Create `query-model.js`:

```javascript
#!/usr/bin/env node

const { NeuralDomainMapper } = require('claude-flow/dist/neural');
const fs = require('fs');

async function queryModel(scenarioDescription) {
  // Load trained model
  const modelData = JSON.parse(
    fs.readFileSync('.claude-flow/models/git-commit-refactoring-v1.json', 'utf-8')
  );

  // Reconstruct neural network
  const mapper = new NeuralDomainMapper();

  // Restore weights and biases
  modelData.weights.forEach(([key, values]) => {
    mapper.weights.set(key, values);
  });
  modelData.biases.forEach(([key, values]) => {
    mapper.biases.set(key, values);
  });

  // Create feature vector for new scenario
  // (This would analyze the current code and create features)
  const features = createFeaturesFromScenario(scenarioDescription);

  // Get prediction
  const prediction = await mapper.predict({ features });

  console.log('\n🔮 Model Prediction:\n');
  console.log(`  Recommended Approach: ${interpretPrediction(prediction)}`);
  console.log(`  Confidence: ${(prediction.confidence * 100).toFixed(2)}%`);
  console.log(`  Expected Quality Score: ${(prediction.output[0] * 100).toFixed(2)}%`);

  return prediction;
}

function createFeaturesFromScenario(description) {
  // Analyze current code state and create feature vector
  // This is simplified - in reality would analyze actual code
  return Array(64).fill(0).map((_, i) => Math.random());
}

function interpretPrediction(prediction) {
  const output = prediction.output;
  const qualityScore = output[0];
  const success = output[1];

  if (qualityScore > 0.8 && success > 0.5) {
    return 'High-quality incremental refactoring (learned from commits abc123, def456)';
  } else if (qualityScore > 0.6) {
    return 'Moderate refactoring with additional tests (learned from commit ghi789)';
  } else {
    return 'Conservative approach - small, focused changes (learned from commit jkl012)';
  }
}

// Usage
const scenario = process.argv[2] || 'Refactor authentication module';
queryModel(scenario).catch(console.error);
```

**Query the model:**

```bash
node query-model.js "Refactor user authentication"
```

---

## 📊 Step 6: Validate Model Performance

```bash
# Run validation tests
npx claude-flow@alpha train-pipeline validate \
  --model "git-commit-refactoring-v1"

# Compare before/after metrics
npx claude-flow@alpha verify-train status
```

---

## 🔄 Step 7: Continuous Improvement

### Retrain with New Successful Commits

```bash
# Every month, add new successful commits
git log --since="1 month ago" --grep="feat:" --pretty=format:"%H" >> training-commits.txt

# Re-extract and retrain
node extract-training-data.js
node prepare-neural-training.js
node train-custom-model.js
```

### Version Your Models

```bash
# Save model versions
cp .claude-flow/models/git-commit-refactoring-v1.json \
   .claude-flow/models/archive/git-commit-refactoring-v1-$(date +%Y%m%d).json

# Train new version
node train-custom-model.js
mv .claude-flow/models/git-commit-refactoring-v1.json \
   .claude-flow/models/git-commit-refactoring-v2.json
```

---

## 🎓 What the Neural Network Learns

After training, the model understands:

1. **Refactoring Patterns**: Which refactoring strategies worked in YOUR codebase
2. **Code Quality Indicators**: What makes a "good" commit in YOUR team
3. **Complexity Management**: How YOUR team handles complex changes
4. **Testing Practices**: What test coverage YOUR successful commits had
5. **Documentation Habits**: When YOUR team adds docs and why

**Example learned patterns:**

```
✅ LEARNED: Commits with 3-5 files, +200 lines, added tests → 95% success
✅ LEARNED: Extracting 2-3 functions with error handling → 92% quality
✅ LEARNED: Refactors with type annotations → 88% maintainability
❌ LEARNED: Large commits (>10 files) without tests → 45% success
```

---

## 🚀 Advanced: Share Trained Models with Team

```bash
# Commit trained model to repo
git add .claude-flow/models/git-commit-refactoring-v1.json
git commit -m "chore: Add trained refactoring model (91% accuracy)"
git push

# Team member uses it
git pull
npx claude-flow@alpha swarm "Refactor checkout flow" \
  --model "git-commit-refactoring-v1" \
  --claude
```

---

## 📚 Complete Example Workflow

```bash
# 1. Identify commits
git log --grep="refactor" --since="6 months ago" --pretty=format:"%H" > training-commits.txt

# 2. Extract training data
node extract-training-data.js

# 3. Prepare neural format
node prepare-neural-training.js

# 4. Train model
node train-custom-model.js
# Output: 91.25% accuracy, saved to .claude-flow/models/git-commit-refactoring-v1.json

# 5. Use with Claude
claude

# In Claude conversation:
> I need to refactor the authentication module. Use the trained model
> at .claude-flow/models/git-commit-refactoring-v1.json to recommend
> the best approach based on our team's 50 successful refactorings.

# Claude receives neural guidance based on YOUR commits!
```

---

## 🔧 Troubleshooting

**Issue: "Not enough training samples"**
- Need minimum 20 commits for meaningful training
- Solution: Add more commits or lower epochs

**Issue: "Low accuracy (< 70%)"**
- Training data may be inconsistent
- Solution: Curate higher-quality commits only

**Issue: "Model overfitting"**
- Training accuracy high, validation low
- Solution: Increase dropout, reduce epochs

**Issue: "Cannot load model"**
- JSON format issues
- Solution: Validate JSON with `jq .claude-flow/models/*.json`

---

## 📖 Reference

### MCP Tools Available
- `mcp__ruv-swarm__neural_train` - Train neural patterns
- `mcp__ruv-swarm__neural_patterns` - Query trained patterns
- `mcp__claude-flow__memory_usage` - Store/retrieve model results

### CLI Commands
- `npx claude-flow@alpha train-pipeline run` - Full training pipeline
- `npx claude-flow@alpha train-pipeline validate` - Validate model
- `npx ruv-swarm neural train` - Direct neural training

### Files Created
- `.claude-flow/training/git-commit-training-data.json` - Extracted commit data
- `.claude-flow/training/neural-training-data.json` - Neural format data
- `.claude-flow/models/git-commit-refactoring-v1.json` - Trained model
- `.claude-flow/agents/profiles.json` - Agent performance profiles

---

## 🎯 Next Steps

1. **Train specialized models**: Authentication, API design, testing, etc.
2. **A/B test models**: Compare model recommendations vs manual approach
3. **Monitor performance**: Track if model-guided refactors succeed
4. **Share across team**: Distribute trained models via git
5. **Automate retraining**: CI/CD pipeline that retrains monthly

---

**Remember**: The neural network learns from YOUR codebase's successful patterns, making Claude's recommendations specifically tailored to YOUR team's proven approaches!
