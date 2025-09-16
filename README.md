# AWS Serverless Twitter Sentiment Analysis Dashboard

Real-time sentiment analysis dashboard using AWS Kinesis, Lambda, and Comprehend for Twitter data processing and visualization.

## 🏗️ Architecture Overview

This project implements a serverless, real-time sentiment analysis pipeline for Twitter data using AWS services:

- **AWS Kinesis Data Streams**: Ingests real-time Twitter data
- **AWS Lambda**: Processes tweets and performs sentiment analysis
- **AWS Comprehend**: Natural language processing for sentiment detection
- **AWS DynamoDB**: Stores processed sentiment data
- **AWS S3**: Stores raw tweet data for archival
- **AWS CloudWatch**: Monitoring and logging
- **AWS API Gateway**: RESTful API for dashboard
- **Frontend Dashboard**: Real-time visualization (React/Vue.js)

## 🚀 Features

- **Real-time Processing**: Stream processing of live Twitter data
- **Sentiment Analysis**: Classifies tweets as positive, negative, or neutral
- **Scalable Architecture**: Serverless design handles variable loads
- **Cost Effective**: Pay-per-use pricing model
- **Dashboard Visualization**: Interactive charts and metrics
- **Historical Analytics**: Trend analysis over time
- **Alert System**: Notifications for sentiment threshold breaches

## 🛠️ Tech Stack

### AWS Services
- Kinesis Data Streams
- Lambda Functions (Python 3.9)
- Comprehend
- DynamoDB
- S3
- CloudWatch
- API Gateway
- IAM

### Frontend
- React.js / Vue.js
- Chart.js / D3.js for visualizations
- WebSocket for real-time updates
- Bootstrap / Material-UI

### Development Tools
- AWS SAM/CDK for Infrastructure as Code
- Python for Lambda functions
- Node.js for frontend
- Docker for local development

## 📋 Prerequisites

- AWS Account with appropriate permissions
- AWS CLI configured
- Python 3.9+
- Node.js 16+
- Twitter Developer Account (for API access)
- AWS SAM CLI (recommended)

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/sandeepkatakam21/aws-serverless-twitter-sentiment.git
cd aws-serverless-twitter-sentiment
```

### 2. Environment Configuration
```bash
# Copy environment template
cp .env.example .env

# Configure your AWS credentials and Twitter API keys
# Edit .env file with your credentials
```

### 3. Deploy Infrastructure
```bash
# Using AWS SAM
sam build
sam deploy --guided

# Or using AWS CDK
npm install -g aws-cdk
cdk deploy
```

### 4. Frontend Setup
```bash
cd frontend
npm install
npm start
```

## 🏗️ Project Structure

```
aws-serverless-twitter-sentiment/
├── lambda/
│   ├── tweet-ingestion/       # Kinesis data ingestion
│   ├── sentiment-analysis/    # Comprehend integration
│   ├── data-storage/         # DynamoDB operations
│   └── api-handler/          # API Gateway handlers
├── infrastructure/
│   ├── sam-template.yaml     # SAM template
│   ├── cdk-stack.py         # CDK stack (alternative)
│   └── cloudformation/      # Raw CloudFormation
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── tests/
│   ├── unit/
│   └── integration/
├── docs/
│   ├── architecture.md
│   └── deployment.md
└── README.md
```

## 🔄 Data Flow

1. **Twitter API** streams tweets to **Kinesis Data Streams**
2. **Lambda Function** processes incoming tweets
3. **AWS Comprehend** analyzes sentiment of each tweet
4. Processed data stored in **DynamoDB** and raw data in **S3**
5. **API Gateway** serves data to frontend dashboard
6. **Real-time Dashboard** displays sentiment metrics and trends

## 📊 Dashboard Features

- **Real-time Sentiment Gauge**: Current sentiment score
- **Historical Trends**: Sentiment over time charts
- **Word Cloud**: Most frequent terms
- **Geographic Analysis**: Sentiment by location (if available)
- **Volume Metrics**: Tweet volume and processing stats
- **Alert Panel**: Notifications for significant sentiment changes

## 🧪 Testing

```bash
# Run unit tests
pytest tests/unit/

# Run integration tests
pytest tests/integration/

# Load testing
python tests/load_test.py
```

## 🚀 Deployment

### Production Deployment
```bash
# Deploy to production
sam deploy --config-env production

# Monitor deployment
aws cloudformation describe-stacks --stack-name twitter-sentiment-prod
```

### Environment Variables
- `TWITTER_BEARER_TOKEN`: Twitter API Bearer Token
- `KINESIS_STREAM_NAME`: Name of Kinesis stream
- `DYNAMODB_TABLE_NAME`: DynamoDB table name
- `S3_BUCKET_NAME`: S3 bucket for raw data storage

## 📈 Monitoring & Logging

- **CloudWatch Metrics**: Monitor Lambda performance and errors
- **CloudWatch Logs**: Detailed application logs
- **X-Ray Tracing**: End-to-end request tracing
- **Custom Dashboards**: Business metrics visualization

## 💰 Cost Optimization

- **Reserved Capacity**: For predictable workloads
- **Lambda Provisioned Concurrency**: For consistent performance
- **S3 Lifecycle Policies**: Archive old data to cheaper storage classes
- **DynamoDB On-Demand**: Pay-per-request pricing for variable workloads

## 🔒 Security

- **IAM Roles**: Least privilege access
- **VPC Configuration**: Network isolation
- **Encryption**: At-rest and in-transit encryption
- **API Authentication**: JWT tokens for dashboard access

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: Check the `docs/` folder for detailed guides
- **Issues**: Report bugs or request features via GitHub Issues
- **Discussions**: Join community discussions for help

## 🙏 Acknowledgments

- AWS Documentation and best practices
- Twitter Developer Community
- Open source contributors

---

**Built with ❤️ using AWS Serverless Technologies**
