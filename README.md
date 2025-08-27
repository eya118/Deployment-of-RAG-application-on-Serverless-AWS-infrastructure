# Serverless RAG  Application with Amazon Nova

A serverless application that provides intelligent capabilities using AWS Bedrock Agents, Knowledge Bases, and Amazon Nova model for energy management and client communication.

## Architecture Overview

This application implements a Retrieval-Augmented Generation (RAG) system using:
- **AWS Bedrock Agent** with Amazon Nova model
- **Knowledge Base** with OpenSearch Serverless for vector storage
- **S3** for document storage and automatic ingestion
- **Lambda Functions** for processing and API endpoints

## Project Structure

```
src/
├── config/
│   ├── buildspec.yaml              # CI/CD build configuration
│   └── bedrock-app-buildspec.yaml  # Alternative build config
├── dependencies/
│   ├── requirements.txt            # Python dependencies
│   └── requiremen_for_longchain_layer.txt
├── functions/
│   ├── bedrock_api.py             # Main API handler for agent invocation
│   ├── document_ingestion.py      # S3 trigger for knowledge base ingestion
│   ├── create_agent.py           # Agent creation utility
│   └── index_creation.py         # OpenSearch index setup
├── iam-roles/
│   └── s3-lamba-bedrock-roles.yaml # IAM role definitions
├── templates/
│   ├── DemoEnvironementBedrockMain.yaml        # Main infrastructure
│   └── DemoEnvironmentBedrockwithAgentSubmain.yaml # Agent-specific resources
└── test/
    ├── burst-test.json           # Load testing configuration
    ├── load-test.yaml           # Performance test specs
    ├── processor.js             # Test processor
    └── test_requirements.txt    # Test dependencies
```

## Core Components

### 1. Bedrock Agent (`AgentResource`)
- **Model**: Amazon Nova Micro (`us.amazon.nova-micro-v1:0`) 
- **Purpose**: Generate professional emails for energy anomaly notifications
- **Features**: 
  - Native tool use support
  - Knowledge base integration
  - Standard prompt templates

### 2. Knowledge Base (`KnowledgeBaseWithAoss`)
- **Storage**: OpenSearch Serverless
- **Embedding**: Amazon Titan Embed Text v2
- **Chunking**: Semantic chunking (300 tokens, 90% threshold)

### 3. Lambda Functions

#### `bedrock_api.py` - Main API Handler
```python
# Handles agent invocation requests
# Supports both direct prompts and anomaly_data format
# Returns structured responses with citations
```

#### `document_ingestion.py` - Auto-Ingestion
```python
# Triggered by S3 events
# Starts knowledge base ingestion jobs
# Processes uploaded documents automatically
```

#### `index_creation.py` - Index Setup
```python
# Creates OpenSearch indexes
# Configures vector mappings for embeddings
# Sets up proper field mappings for Bedrock
```

## Configuration

### Environment Variables
- `AGENT_ID`: Bedrock Agent identifier
- `AGENT_ALIAS_ID`: Agent alias for invocation
- `knowledge_base_id`: Knowledge base identifier
- `data_source_id`: S3 data source identifier

### Model Configuration
```yaml
FoundationModel: us.amazon.nova-micro-v1:0
# No custom prompt overrides needed - Nova supports tool use natively
```

## API Usage

### Invoke Agent
```json
POST /invoke-agent
{
  "prompt": "Analyze this energy anomaly: Device 'Solar Panel A' exceeded threshold..."
}
```

### Anomaly Data Format
```json
{
  "anomaly_data": {
    "device": {"label": "Solar Panel A"},
    "type": {
      "details": {
        "thresholdType": "exceeded",
        "measuredValue": "150kW",
        "threshold": "100kW",
        "unit": "kW",
        "Value": "150",
        "detectedAt": "2024-01-15T10:30:00Z"
      }
    }
  }
}
```

### Response Format
```json
{
  "answer": "Subject: Energy Anomaly Alert - Solar Panel A\n\nDear Customer...",
  "citations": [
    {
      "source": "s3://bucket/document.pdf",
      "page": "5"
    }
  ]
}
```

## Deployment

### Prerequisites
- AWS CLI configured
- SAM CLI installed
- Python 3.11
- Required IAM permissions

### Build & Deploy
```bash
# Install dependencies
pip install -r src/dependencies/requirements.txt

# Build with SAM
sam build --template-file src/templates/DemoEnvironementBedrockMain.yaml

# Deploy
sam deploy --guided
```

### CI/CD Pipeline
The project includes CodeBuild configuration (`buildspec.yaml`) for automated deployment:
1. Install dependencies
2. Run SAM build
3. Package application
4. Deploy to AWS
5. Handle deployment failures with stack cleanup

## Dependencies

### Core Dependencies
```txt
crhelper          # CloudFormation custom resources
opensearch-py     # OpenSearch client
PyPDF2           # PDF processing
boto3            # AWS SDK
```

### Development Dependencies
- AWS SAM CLI
- Python 3.11 runtime
- AWS CodeBuild for CI/CD

## Key Features

### 1. Amazon Nova Integration
- Native function calling support
- No custom prompt overrides required
- Optimized for professional email generation

### 2. Automatic Document Processing
- S3 event-driven ingestion
- Semantic chunking for better retrieval
- Real-time knowledge base updates

### 3. Professional Email Generation
- Structured email format (Subject, Body, Recommendations)
- Energy management domain expertise
- Citation support for transparency

### 4. Scalable Architecture
- Serverless components for cost efficiency
- Auto-scaling based on demand
- Regional deployment support

## Troubleshooting

### Common Issues

1. **Nova Model Access**: Ensure model access is granted in your AWS region
2. **IAM Permissions**: Verify all services have proper cross-service permissions
3. **OpenSearch Index**: Ensure vector dimensions match embedding model (1024 for Titan)
4. **Regional Availability**: Nova models are available in specific regions

### Monitoring
- CloudWatch logs for all Lambda functions
- Bedrock Agent execution traces
- OpenSearch cluster metrics

## Security Considerations

- IAM roles follow least privilege principle
- S3 buckets with appropriate access policies
- VPC endpoints for secure service communication
- Encryption at rest and in transit

## Performance Optimization

- Semantic chunking for better retrieval accuracy
- Optimized vector search parameters
- Efficient Lambda memory allocation
- Regional deployment for reduced latency

## Contributing

1. Follow existing code structure
2. Update documentation for new features
3. Test with sample anomaly data
4. Ensure CloudFormation templates validate
5. Update dependencies as needed