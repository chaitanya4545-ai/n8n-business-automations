# Webhook AI Processor

A powerful n8n workflow that receives webhook requests and processes them through AI models for intelligent automation.

## 📋 Overview

This workflow demonstrates how to:
- Set up webhook endpoints in n8n
- Validate incoming data
- Process requests through OpenAI's GPT models
- Format and return AI-generated responses
- Handle errors gracefully

## 🎯 Use Cases

- **Customer Support**: Automatically respond to customer inquiries
- **Content Generation**: Generate content based on user prompts
- **Data Analysis**: Analyze text data and extract insights
- **Chatbot Backend**: Power conversational AI applications
- **Text Processing**: Summarize, translate, or transform text

## 📦 Prerequisites

- n8n instance (v1.0.0+)
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- Basic understanding of webhooks and JSON

## 🚀 Installation

### Step 1: Import Workflow

1. Download `webhook-ai-processor-v1.json`
2. In n8n, go to **Workflows** → **Import from File**
3. Select the downloaded file
4. Click **Import**

### Step 2: Configure OpenAI Credentials

1. Go to **Settings** → **Credentials**
2. Click **Add Credential** → **OpenAI**
3. Enter your OpenAI API key
4. Save the credential
5. In the workflow, click on the **OpenAI** node
6. Select your credential from the dropdown

### Step 3: Get Webhook URL

1. Click on the **Webhook** node
2. Copy the **Production URL** or **Test URL**
3. This is your endpoint for sending requests

## 📝 Configuration

### Webhook Settings

The webhook accepts POST requests with JSON payloads:

```json
{
  "message": "Your prompt or question here",
  "requestId": "optional-unique-id"
}
```

### AI Model Settings

In the **OpenAI** node, you can configure:

- **Model**: `gpt-4`, `gpt-3.5-turbo`, etc.
- **Temperature**: 0.0 (deterministic) to 1.0 (creative)
- **Max Tokens**: Maximum response length
- **System Message**: Set AI behavior and context

### Response Format

Successful response:
```json
{
  "success": true,
  "requestId": "abc123",
  "timestamp": "2025-11-26T09:31:22.000Z",
  "input": "Your original message",
  "output": "AI-generated response",
  "model": "gpt-4",
  "tokensUsed": 150
}
```

Error response:
```json
{
  "success": false,
  "error": "Error message",
  "timestamp": "2025-11-26T09:31:22.000Z",
  "requestId": "abc123"
}
```

## 🧪 Testing

### Using cURL

```bash
curl -X POST \
  https://your-n8n-instance.com/webhook/ai-processor \
  -H 'Content-Type: application/json' \
  -d '{
    "message": "Explain quantum computing in simple terms",
    "requestId": "test-001"
  }'
```

### Using Postman

1. Create a new POST request
2. URL: Your webhook URL
3. Headers: `Content-Type: application/json`
4. Body (raw JSON):
   ```json
   {
     "message": "Write a haiku about automation",
     "requestId": "postman-test"
   }
   ```
5. Send request

### Using JavaScript

```javascript
async function callAIProcessor(message) {
  const response = await fetch('YOUR_WEBHOOK_URL', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      message: message,
      requestId: Date.now().toString()
    })
  });
  
  return await response.json();
}

// Usage
callAIProcessor('What is n8n?')
  .then(result => console.log(result))
  .catch(error => console.error(error));
```

## 🔧 Customization

### Adding System Prompts

Modify the **OpenAI** node to include a system message:

```javascript
{
  "messages": {
    "values": [
      {
        "role": "system",
        "content": "You are a helpful assistant specialized in technical documentation."
      },
      {
        "role": "user",
        "content": "={{ $json.message }}"
      }
    ]
  }
}
```

### Adding Rate Limiting

Add a **Rate Limit** node before the OpenAI node:

1. Add **Function** node
2. Implement rate limiting logic
3. Store request counts in workflow static data

### Adding Logging

Insert a **HTTP Request** node to log to external services:

1. Add node after **Format Response**
2. Configure to send to your logging service
3. Include request/response data

### Switching AI Providers

Replace the **OpenAI** node with:
- **Anthropic** (Claude)
- **Google PaLM**
- **Hugging Face**
- **Custom API**

## 🐛 Troubleshooting

### Webhook Not Receiving Requests

**Issue**: Webhook doesn't trigger

**Solutions**:
- Verify webhook URL is correct
- Check firewall/network settings
- Ensure n8n is running
- Test with the Test URL first

### OpenAI API Errors

**Issue**: 401 Unauthorized

**Solutions**:
- Verify API key is correct
- Check API key hasn't expired
- Ensure billing is set up on OpenAI account

**Issue**: 429 Rate Limit

**Solutions**:
- Implement rate limiting in workflow
- Upgrade OpenAI plan
- Add retry logic with exponential backoff

### Invalid Response Format

**Issue**: Response doesn't match expected format

**Solutions**:
- Check **Format Response** node logic
- Verify AI response structure
- Add data validation

## 📊 Monitoring

### Execution Logs

1. Go to **Executions** in n8n
2. Filter by this workflow
3. Review success/failure rates
4. Check execution times

### Key Metrics to Track

- **Success Rate**: Percentage of successful executions
- **Response Time**: Average time to process requests
- **Token Usage**: Monitor OpenAI costs
- **Error Types**: Common failure patterns

## 🔐 Security

### Best Practices

- ✅ Use HTTPS for webhook URLs
- ✅ Implement webhook signature validation
- ✅ Sanitize user inputs
- ✅ Set rate limits
- ✅ Monitor for abuse
- ❌ Don't expose API keys in responses
- ❌ Don't log sensitive data

### Adding Authentication

Add a **Function** node to validate requests:

```javascript
const authHeader = $input.item.json.headers.authorization;
const expectedToken = 'YOUR_SECRET_TOKEN';

if (authHeader !== `Bearer ${expectedToken}`) {
  throw new Error('Unauthorized');
}

return $input.item;
```

## 💡 Advanced Features

### Streaming Responses

For real-time streaming:
1. Use OpenAI's streaming API
2. Implement Server-Sent Events (SSE)
3. Update webhook response handling

### Multi-Model Support

Route to different models based on input:
1. Add **Switch** node after validation
2. Route based on message type/complexity
3. Use different AI nodes for each path

### Conversation Memory

Implement context retention:
1. Store conversation history in database
2. Retrieve previous messages
3. Include in AI context

## 📚 Related Workflows

- **Data Transformation Pipeline**: Process AI outputs
- **Notification System**: Alert on AI processing results
- **Automated Testing**: Validate AI responses

## 🤝 Contributing

Found a bug or have an improvement? Please open an issue or submit a pull request!

## 📄 License

MIT License - See main repository LICENSE file

---

**Need help?** Check the [main documentation](../../docs/setup-guide.md) or open an issue!
