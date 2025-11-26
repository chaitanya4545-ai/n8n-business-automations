# Setup Guide

This guide will help you set up and configure the n8n automation workflows in this repository.

## Prerequisites

Before you begin, ensure you have:

- **n8n Instance**: Either self-hosted or n8n Cloud account
  - Self-hosted: n8n v1.0.0 or higher
  - Node.js 18.x or higher (for self-hosted)
- **API Access**: Credentials for services you plan to integrate
- **Basic Knowledge**: Understanding of JSON, REST APIs, and webhooks

## Installation Options

### Option 1: n8n Cloud

1. Sign up at [n8n.cloud](https://n8n.cloud)
2. Create a new workflow
3. Import workflow JSON files from this repository
4. Configure credentials

### Option 2: Self-Hosted (Docker)

```bash
# Pull the latest n8n image
docker pull n8nio/n8n

# Run n8n
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Access n8n at `http://localhost:5678`

### Option 3: Self-Hosted (npm)

```bash
# Install n8n globally
npm install n8n -g

# Start n8n
n8n start
```

## Importing Workflows

### Step 1: Download Workflow Files

Clone this repository or download individual workflow JSON files:

```bash
git clone https://github.com/yourusername/n8n-automation-workflows.git
cd n8n-automation-workflows
```

### Step 2: Import into n8n

1. Open your n8n instance
2. Click **"Workflows"** in the left sidebar
3. Click **"Add Workflow"** → **"Import from File"**
4. Select the workflow JSON file
5. Click **"Import"**

### Step 3: Configure Credentials

Each workflow may require different credentials. Common ones include:

#### OpenAI API
1. Go to **Settings** → **Credentials**
2. Click **"Add Credential"** → **"OpenAI"**
3. Enter your API key
4. Save

#### HTTP Authentication
1. Add credential → **"Header Auth"** or **"Basic Auth"**
2. Configure based on your API requirements

#### Webhook Configuration
1. Open the workflow
2. Click on the Webhook node
3. Note the webhook URL
4. Configure in your external service

## Environment Configuration

### Setting Environment Variables

For self-hosted installations, create a `.env` file:

```env
# n8n Configuration
N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=http

# Webhook URL
WEBHOOK_URL=http://localhost:5678/webhook

# Database (optional, defaults to SQLite)
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=localhost
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=your_password

# Security
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=your_secure_password

# Timezone
GENERIC_TIMEZONE=America/New_York
```

### Workflow Variables

Each workflow may use variables. To set them:

1. Open the workflow
2. Click **"Settings"** (gear icon)
3. Go to **"Variables"**
4. Add your variables:
   - `API_ENDPOINT`
   - `RETRY_COUNT`
   - `TIMEOUT_MS`
   - etc.

## Credential Setup by Workflow

### Webhook AI Processor

Required credentials:
- **OpenAI API** or **Anthropic API**
- **Webhook** (automatically configured)

Setup:
1. Get API key from [OpenAI](https://platform.openai.com/api-keys)
2. Add OpenAI credential in n8n
3. Update the AI node in the workflow to use your credential

### Data Transformation Pipeline

Required credentials:
- **HTTP Request** credentials for source APIs
- **Database** credentials (if using database nodes)

Setup:
1. Configure HTTP authentication for each API
2. Set up database connection if needed
3. Test connections

### Automated Testing Flow

Required credentials:
- **HTTP Request** for API endpoints to test
- **Slack** or **Email** for notifications (optional)

Setup:
1. Configure test endpoint credentials
2. Set up notification channels
3. Configure schedule (cron expression)

### Notification System

Required credentials:
- **Email** (SMTP)
- **Slack**
- **Discord**
- **Telegram** (as needed)

Setup:
1. Configure each notification channel
2. Test each integration
3. Set up routing logic

## Testing Your Setup

### 1. Test Webhook Workflows

```bash
# Test webhook with curl
curl -X POST \
  http://localhost:5678/webhook/your-webhook-path \
  -H 'Content-Type: application/json' \
  -d '{
    "test": "data",
    "message": "Hello from test"
  }'
```

### 2. Test Scheduled Workflows

1. Open the workflow
2. Click **"Execute Workflow"** button
3. Check execution log for errors
4. Verify output

### 3. Monitor Executions

1. Go to **"Executions"** in the sidebar
2. View execution history
3. Check for errors or warnings
4. Review execution time and data

## Troubleshooting

### Common Issues

#### Webhook Not Triggering

**Problem**: Webhook doesn't receive requests

**Solutions**:
- Check firewall settings
- Verify webhook URL is correct
- Ensure n8n is running and accessible
- Check webhook path matches configuration

#### Authentication Errors

**Problem**: API calls fail with 401/403 errors

**Solutions**:
- Verify credentials are correct
- Check API key hasn't expired
- Ensure proper permissions are granted
- Test credentials outside n8n

#### Workflow Timeout

**Problem**: Workflow execution times out

**Solutions**:
- Increase timeout in workflow settings
- Optimize workflow logic
- Check for infinite loops
- Review API response times

#### Data Format Errors

**Problem**: JSON parsing or data transformation fails

**Solutions**:
- Validate input JSON structure
- Check field mappings
- Use Set node to debug data
- Enable workflow execution logging

### Getting Help

If you encounter issues:

1. **Check Logs**: Review execution logs in n8n
2. **Test Nodes**: Execute individual nodes to isolate issues
3. **Community**: Visit [n8n Community Forum](https://community.n8n.io/)
4. **Documentation**: Check [n8n Docs](https://docs.n8n.io/)
5. **GitHub Issues**: Open an issue in this repository

## Security Best Practices

### Credential Management

- ✅ Use n8n's credential system
- ✅ Never hardcode API keys in workflows
- ✅ Rotate credentials regularly
- ✅ Use environment variables for sensitive data
- ❌ Don't commit credentials to Git

### Webhook Security

- ✅ Use webhook signature validation
- ✅ Implement rate limiting
- ✅ Use HTTPS in production
- ✅ Validate input data
- ❌ Don't expose webhooks without authentication

### Access Control

- ✅ Enable basic authentication
- ✅ Use strong passwords
- ✅ Limit user permissions
- ✅ Monitor access logs
- ❌ Don't share admin credentials

## Performance Optimization

### Tips for Better Performance

1. **Batch Processing**: Process items in batches when possible
2. **Caching**: Use Set node to cache frequently accessed data
3. **Parallel Execution**: Enable parallel processing for independent tasks
4. **Error Handling**: Implement proper error handling to avoid retries
5. **Monitoring**: Set up execution monitoring and alerts

### Resource Management

- Monitor memory usage
- Set appropriate timeout values
- Limit concurrent executions
- Clean up old execution data
- Use database for large datasets

## Next Steps

After setup:

1. ✅ Import your first workflow
2. ✅ Configure credentials
3. ✅ Test with sample data
4. ✅ Review execution logs
5. ✅ Customize for your use case
6. ✅ Deploy to production
7. ✅ Set up monitoring

## Additional Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [Workflow Examples](https://n8n.io/workflows)
- [API Integration Guides](https://docs.n8n.io/integrations/)

---

**Ready to automate?** Start with the [Webhook AI Processor](../workflows/webhook-ai-processor/) workflow for a quick introduction!
