# Deployment Guide: AI Automation Agency System
> **Architecture & Deployment Instructions using Cloudflare Sandbox SDK**

This document outlines the complete architecture and deployment strategy for building a scalable, client-facing AI agency system using the Cloudflare Sandbox SDK.

---

## 1. The Architecture (The "3-Layer Cake")

To serve multiple clients securely and efficiently, we leverage Cloudflare's edge infrastructure for a streamlined, serverless architecture.

| Layer | Component | Service Provider | Responsibility |
| :--- | :--- | :--- | :--- |
| **1. Frontend** | **Next.js** | **Cloudflare Pages** | The Client UI. Handles Auth, Forms, and Chat. |
| **2. Manager + Worker** | **Cloudflare Workers + Sandbox DO** | **Cloudflare** | The API and Sandbox. Handles Webhooks, Auth, Orchestration, AND Agent Execution. |
| **3. Memory** | **PostgreSQL/D1** | **Supabase or Cloudflare D1** | The Database. Stores Logs, Schedules, Vectors, and User Data. |

### Why This Architecture?

**Advantages over traditional setups:**
- **Single Platform**: Everything runs on Cloudflare's edge network
- **Global Performance**: 300+ data centers worldwide = lower latency
- **Simplified DevOps**: No separate orchestration server needed
- **Cost Efficient**: Serverless pricing, pay only for what you use
- **Integrated Ecosystem**: Workers, Pages, D1, R2, Durable Objects all work together

---

## 2. Deployment Workflow

### Step A: The "Worker + Sandbox" (Cloudflare)
*This is where both the API and the agent execution environment live.*

#### 2.1: Set Up Your Worker Project

```bash
# Create a new project from the minimal template
npm create cloudflare@latest my-agency-worker -- --template=cloudflare/sandbox-sdk/examples/minimal
cd my-agency-worker
```

#### 2.2: Customize the Container Environment

The Cloudflare Sandbox SDK uses Docker containers based on Ubuntu 22.04. To add custom dependencies:

1. **Create a custom Dockerfile** (optional - default includes Python 3.11, Node.js 20, Git):

```dockerfile
# Extend the base Cloudflare sandbox image
FROM cloudflare/sandbox:latest

# Add your custom dependencies
RUN apt-get update && apt-get install -y \
    ffmpeg \
    imagemagick \
    && rm -rf /var/lib/apt/lists/*

# Install Python packages
RUN pip3 install --no-cache-dir \
    openai \
    anthropic \
    langchain \
    beautifulsoup4 \
    selenium
```

2. **Build locally for testing** (optional):

```bash
npm run docker:rebuild
```

> **Note:** For production, Cloudflare automatically builds and manages container images when you deploy.

#### 2.3: Configure Your Worker

Edit `wrangler.toml`:

```toml
name = "ai-agency-api"
main = "src/index.ts"
compatibility_date = "2024-01-01"

# Enable Durable Objects for Sandbox
[[durable_objects.bindings]]
name = "Sandbox"
class_name = "Sandbox"

# Add Cron triggers for scheduled tasks
[triggers]
crons = ["0 * * * *"]  # Every hour

# Database binding (choose one)
[[d1_databases]]
binding = "DB"
database_name = "agency-db"
database_id = "your-database-id"

# Or use external Supabase
[vars]
SUPABASE_URL = "https://your-project.supabase.co"

# Secrets (set with: wrangler secret put SECRET_NAME)
# - ANTHROPIC_API_KEY
# - SUPABASE_KEY
```

#### 2.4: Implement Your Manager Logic

Create `src/index.ts`:

```typescript
import { getSandbox, proxyToSandbox, type Sandbox } from '@cloudflare/sandbox';

export { Sandbox } from '@cloudflare/sandbox';

type Env = {
  Sandbox: DurableObjectNamespace<Sandbox>;
  DB: D1Database; // Or Supabase connection
  ANTHROPIC_API_KEY: string;
  SUPABASE_URL?: string;
  SUPABASE_KEY?: string;
};

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // Required for preview URLs (if exposing services)
    const proxyResponse = await proxyToSandbox(request, env);
    if (proxyResponse) return proxyResponse;

    const url = new URL(request.url);

    // CORS headers for frontend
    const corsHeaders = {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
    };

    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: corsHeaders });
    }

    try {
      // Route: Manual Client Entry
      if (url.pathname === '/api/run-agent' && request.method === 'POST') {
        const { userId, taskData, token } = await request.json();

        // Verify JWT token with Supabase
        const authValid = await verifySupabaseToken(token, env);
        if (!authValid) {
          return Response.json({ error: 'Unauthorized' }, { status: 401 });
        }

        // Get or create sandbox for this user
        const sandbox = getSandbox(env.Sandbox, `user-${userId}`);

        // Write task data to sandbox filesystem
        await sandbox.writeFile('/workspace/task.json', JSON.stringify(taskData));

        // Execute agent
        const result = await sandbox.exec(
          'python3 /workspace/agent.py /workspace/task.json',
          { streaming: false }
        );

        if (!result.success) {
          return Response.json(
            { error: 'Agent execution failed', stderr: result.stderr },
            { status: 500, headers: corsHeaders }
          );
        }

        // Save result to Supabase
        await saveToSupabase(env, 'reports', {
          user_id: userId,
          task_data: taskData,
          result: result.stdout,
          created_at: new Date().toISOString(),
        });

        return Response.json(
          { success: true, output: result.stdout },
          { headers: corsHeaders }
        );
      }

      // Route: Webhook Handler (HubSpot, Zapier, etc.)
      if (url.pathname === '/webhooks/hubspot' && request.method === 'POST') {
        const webhook = await request.json();

        // Fire-and-forget: Spin up sandbox for this lead
        const sandbox = getSandbox(env.Sandbox, `lead-${webhook.leadId}`);

        // Don't await - return immediately
        sandbox.exec(`python3 /workspace/process_lead.py '${JSON.stringify(webhook)}'`);

        return Response.json({ received: true }, { headers: corsHeaders });
      }

      // Route: Real-time Chat (WebSocket upgrade)
      if (url.pathname === '/chat') {
        const upgradeHeader = request.headers.get('Upgrade');
        if (upgradeHeader !== 'websocket') {
          return new Response('Expected WebSocket', { status: 426 });
        }

        // WebSocket implementation would go here
        // See Feature 4 below for details
        return new Response('WebSocket endpoint', { status: 501 });
      }

      return new Response('Not found', { status: 404, headers: corsHeaders });
    } catch (error) {
      console.error('Error:', error);
      return Response.json(
        { error: error.message },
        { status: 500, headers: corsHeaders }
      );
    }
  },

  // Scheduled tasks (runs on cron schedule from wrangler.toml)
  async scheduled(event: ScheduledEvent, env: Env) {
    console.log('Running scheduled task check...');

    // Query database for tasks that need processing
    const leads = await querySupabase(env, 'leads', {
      next_check: { lt: new Date().toISOString() },
    });

    // Process each lead in a separate sandbox
    for (const lead of leads) {
      const sandbox = getSandbox(env.Sandbox, `lead-${lead.id}`);

      try {
        const result = await sandbox.exec(
          `python3 /workspace/check_replies.py ${lead.id}`
        );

        // Update database with results
        await saveToSupabase(env, 'leads', {
          id: lead.id,
          last_checked: new Date().toISOString(),
          status: result.success ? 'checked' : 'failed',
        });
      } catch (error) {
        console.error(`Failed to process lead ${lead.id}:`, error);
      }
    }
  },
};

// Helper: Verify Supabase JWT token
async function verifySupabaseToken(token: string, env: Env): Promise<boolean> {
  if (!env.SUPABASE_URL || !env.SUPABASE_KEY) return false;

  try {
    const response = await fetch(`${env.SUPABASE_URL}/auth/v1/user`, {
      headers: {
        Authorization: `Bearer ${token}`,
        apikey: env.SUPABASE_KEY,
      },
    });
    return response.ok;
  } catch {
    return false;
  }
}

// Helper: Save data to Supabase
async function saveToSupabase(env: Env, table: string, data: any) {
  if (!env.SUPABASE_URL || !env.SUPABASE_KEY) return;

  await fetch(`${env.SUPABASE_URL}/rest/v1/${table}`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      apikey: env.SUPABASE_KEY,
      Authorization: `Bearer ${env.SUPABASE_KEY}`,
      Prefer: 'return=minimal',
    },
    body: JSON.stringify(data),
  });
}

// Helper: Query Supabase
async function querySupabase(env: Env, table: string, filters: any) {
  if (!env.SUPABASE_URL || !env.SUPABASE_KEY) return [];

  const params = new URLSearchParams();
  for (const [key, value] of Object.entries(filters)) {
    if (typeof value === 'object' && 'lt' in value) {
      params.append(key, `lt.${value.lt}`);
    } else {
      params.append(key, `eq.${value}`);
    }
  }

  const response = await fetch(
    `${env.SUPABASE_URL}/rest/v1/${table}?${params}`,
    {
      headers: {
        apikey: env.SUPABASE_KEY,
        Authorization: `Bearer ${env.SUPABASE_KEY}`,
      },
    }
  );

  return response.json();
}
```

#### 2.5: Create Your Agent Code

Create `agent.py` in your project (this will be uploaded to sandboxes):

```python
#!/usr/bin/env python3
import sys
import json

def main():
    # Read task data
    with open(sys.argv[1], 'r') as f:
        task = json.load(f)

    # Your agent logic here
    result = {
        "status": "completed",
        "findings": "Analysis complete",
        "data": task
    }

    print(json.dumps(result))

if __name__ == "__main__":
    main()
```

Then upload it to sandboxes on first run:

```typescript
// In your worker, before executing:
const agentCode = await readFileFromR2(env, 'agent.py'); // Or bundle it
await sandbox.writeFile('/workspace/agent.py', agentCode);
```

#### 2.6: Deploy to Cloudflare

```bash
# Set secrets
wrangler secret put ANTHROPIC_API_KEY
wrangler secret put SUPABASE_KEY

# Deploy
wrangler deploy
```

Your API is now live at: `https://ai-agency-api.your-subdomain.workers.dev`

---

### Step B: The "Memory" (Supabase or Cloudflare D1)

#### Option 1: Supabase (Recommended for Rich Features)

1. **Create Project**: Go to [supabase.com](https://supabase.com)
2. **Enable Auth**: Settings → Authentication → Enable Email/Google providers
3. **Create Tables**:

```sql
-- Leads table
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id),
  company_name TEXT,
  url TEXT,
  status TEXT DEFAULT 'pending',
  next_check TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Reports table
CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id),
  task_data JSONB,
  result TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;
ALTER TABLE reports ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see their own data
CREATE POLICY "Users can view own leads" ON leads
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can view own reports" ON reports
  FOR SELECT USING (auth.uid() = user_id);
```

4. **Get Credentials**: Settings → API → Copy URL and `anon` key

#### Option 2: Cloudflare D1 (For Simpler, Edge-Native Setup)

```bash
# Create database
wrangler d1 create agency-db

# Run migrations
wrangler d1 execute agency-db --file=./schema.sql
```

---

### Step C: The "Frontend" (Cloudflare Pages)

#### 3.1: Create Next.js Project

```bash
npx create-next-app@latest my-agency-frontend
cd my-agency-frontend
npm install @supabase/supabase-js
```

#### 3.2: Configure Supabase Client

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

#### 3.3: Create API Integration

```typescript
// lib/api.ts
export async function runAgent(taskData: any) {
  const { data: { session } } = await supabase.auth.getSession();

  const response = await fetch('https://ai-agency-api.your-subdomain.workers.dev/api/run-agent', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      userId: session?.user.id,
      token: session?.access_token,
      taskData,
    }),
  });

  return response.json();
}
```

#### 3.4: Deploy to Cloudflare Pages

```bash
# Build
npm run build

# Deploy (connect GitHub repo in Cloudflare dashboard)
# Or use Wrangler:
npx wrangler pages deploy ./out
```

---

## 3. Feature Implementation Guides

### Feature 1: Manual Client Entry (Web UI)
**Use Case**: Client logs in and fills a form: "Research this lead: acme.com".

**Flow:**
1. **Frontend**: Client submits form → Next.js sends `POST /api/run-agent` to Cloudflare Worker with JWT token
2. **Worker**: Verifies token → Spins up Sandbox DO → Passes `{ url: "acme.com" }` to agent
3. **Sandbox**: Agent runs research → Generates report → Saves to Supabase `reports` table
4. **Frontend**: Supabase Realtime pushes new report to client's dashboard instantly

**Code**: See Step A, Section 2.4 - Route: `/api/run-agent`

---

### Feature 2: Incoming Webhooks (CRM Triggers)
**Use Case**: New lead lands in HubSpot → Triggers agent automatically.

**Setup:**
1. In HubSpot: Settings → Integrations → Webhooks → Add webhook URL:
   ```
   https://ai-agency-api.your-subdomain.workers.dev/webhooks/hubspot
   ```

2. Worker handles webhook (see `/webhooks/hubspot` route in Step A)

3. Fire-and-forget execution - webhook returns immediately while agent runs in background

**Security**: Add webhook signature verification:

```typescript
// Verify HubSpot signature
const signature = request.headers.get('X-HubSpot-Signature');
const isValid = await verifyHubSpotSignature(await request.text(), signature, env.HUBSPOT_SECRET);
if (!isValid) {
  return Response.json({ error: 'Invalid signature' }, { status: 401 });
}
```

---

### Feature 3: Scheduled Tasks & Long Delays
**Use Case**: "Send email. If no reply in 3 days, send reminder."

**Strategy**: Do NOT keep the agent running. Use a "Wake Up" architecture with Cloudflare Cron Triggers.

**Implementation:**

1. **Day 0**: Agent sends email, writes to database:
   ```typescript
   await saveToSupabase(env, 'leads', {
     id: leadId,
     status: 'awaiting_reply',
     next_check: new Date(Date.now() + 3 * 24 * 60 * 60 * 1000).toISOString(),
   });
   // Agent finishes, sandbox closes
   ```

2. **The Scheduler**: Configure in `wrangler.toml`:
   ```toml
   [triggers]
   crons = ["0 */4 * * *"]  # Every 4 hours
   ```

3. **Day 3**: Scheduler finds the lead (see `scheduled()` handler in Step A, Section 2.4)
   - Queries database for leads where `next_check < NOW()`
   - Spins up new Sandbox for each lead
   - Runs `check_replies.py` with context: "Check replies for Lead #123"

**Advanced**: For more complex scheduling, use [Cloudflare Queues](https://developers.cloudflare.com/queues/) for delayed job processing.

---

### Feature 4: Real-Time Chat
**Use Case**: Client chats with agent to refine requirements.

**Implementation using WebSockets + Durable Objects:**

```typescript
// worker.ts - WebSocket route
if (url.pathname === '/chat') {
  const upgradeHeader = request.headers.get('Upgrade');
  if (upgradeHeader !== 'websocket') {
    return new Response('Expected WebSocket', { status: 426 });
  }

  const userId = url.searchParams.get('userId');
  const sandbox = getSandbox(env.Sandbox, `chat-${userId}`);

  // Create WebSocket pair
  const [client, server] = Object.values(new WebSocketPair());

  // Accept connection
  server.accept();

  // Start streaming agent process
  const process = await sandbox.spawn('python3 /workspace/chat_agent.py', {
    streaming: true,
  });

  // Forward agent output to WebSocket
  const decoder = new TextDecoder();
  for await (const chunk of process.stdout) {
    server.send(decoder.decode(chunk));
  }

  // Handle messages from client
  server.addEventListener('message', async (event) => {
    await sandbox.writeFile('/tmp/user_message.txt', event.data);
    // Trigger agent to process message
  });

  return new Response(null, {
    status: 101,
    webSocket: client,
  });
}
```

**Frontend (React):**

```typescript
const ws = new WebSocket('wss://ai-agency-api.your-subdomain.workers.dev/chat?userId=123');

ws.onmessage = (event) => {
  console.log('Agent:', event.data);
  setMessages(prev => [...prev, { role: 'agent', content: event.data }]);
};

ws.send(JSON.stringify({ message: 'Hello, agent!' }));
```

---

## 4. Cost & Scaling Analysis

### Cloudflare Pricing (as of 2024)

**Workers + Durable Objects:**
- Free tier: 100,000 requests/day
- Paid: $5/month for 10M requests
- Durable Objects: $0.15 per million requests + $0.20/GB storage

**Sandbox Containers:**
- Pay-as-you-go based on execution time
- No idle costs - only pay when agent is actively working
- Example: 1,000 tasks × 1 minute each = ~16 hours of compute

**Cloudflare Pages:**
- Free tier: 500 builds/month, unlimited requests
- Paid: $20/month for advanced features

**Total Estimated Cost for Small Agency:**
- 10,000 agent executions/month (avg 2 min each): ~$10-20
- Workers + DO: Free tier or ~$5
- Pages: Free
- **Total: $10-25/month** (excluding Supabase)

**Supabase:**
- Free tier: 500MB database, 2GB bandwidth
- Pro: $25/month for 8GB database, 250GB bandwidth

**Comparison to E2B + Railway:**
- Railway: $5/month minimum + usage
- E2B: Pay-per-execution (similar to Cloudflare)
- **Cloudflare advantage**: Single platform, better free tier, global edge

---

## 5. Production Deployment Checklist

### Pre-Deployment

- [ ] **Environment Variables**: All secrets set via `wrangler secret put`
- [ ] **Database**: Tables created, RLS policies configured
- [ ] **Auth**: Supabase Auth enabled, providers configured
- [ ] **Custom Domain**: Configure for production (required for preview URLs)
  - [ ] Add domain in Cloudflare dashboard
  - [ ] Configure wildcard DNS: `*.api.yourdomain.com` → Worker
- [ ] **Testing**: All features tested locally with `wrangler dev`

### Deployment Steps

```bash
# 1. Deploy Worker
wrangler deploy

# 2. Deploy Frontend
npx wrangler pages deploy ./out --project-name=my-agency-frontend

# 3. Verify deployment
curl https://ai-agency-api.your-subdomain.workers.dev/health
```

### Post-Deployment

- [ ] **Monitor Logs**: `wrangler tail` for real-time logs
- [ ] **Set up Analytics**: Cloudflare Dashboard → Workers → Analytics
- [ ] **Configure Alerts**: Set up error notifications
- [ ] **Documentation**: Document API endpoints for team
- [ ] **Rate Limiting**: Implement if needed using Cloudflare Rate Limiting

---

## 6. Migration from E2B

If you're migrating from an existing E2B + Railway setup:

### Step 1: Environment Translation

| E2B | Cloudflare Sandbox SDK |
|-----|------------------------|
| `e2b.toml` | `Dockerfile` (packages/sandbox/Dockerfile) |
| Template ID | Durable Object namespace |
| E2B SDK `sandbox.run()` | `sandbox.exec()` |
| Railway FastAPI app | Cloudflare Worker |

### Step 2: Code Migration

**Before (E2B + Railway):**
```python
# Railway FastAPI
from e2b import Sandbox

@app.post("/run")
async def run_agent(data: dict):
    sandbox = Sandbox(template="s3d-2k9s8d7f")
    result = sandbox.run("python3 agent.py")
    return {"output": result.stdout}
```

**After (Cloudflare):**
```typescript
// Cloudflare Worker
if (url.pathname === '/run') {
  const sandbox = getSandbox(env.Sandbox, 'default');
  const result = await sandbox.exec('python3 agent.py');
  return Response.json({ output: result.stdout });
}
```

### Step 3: Deploy

1. Remove Railway app
2. Cancel E2B subscription (after testing)
3. Update frontend API URLs
4. Deploy Cloudflare Worker

**Downtime**: Can be zero - run both in parallel during migration, then switch DNS/URLs.

---

## 7. Troubleshooting

### Common Issues

**"Container not found" errors:**
- First deployment takes 2-3 minutes to provision containers
- Wait and retry

**CORS errors from frontend:**
- Ensure CORS headers are set in Worker responses (see Step A, Section 2.4)

**Slow cold starts:**
- Expected on first run (~2-3 min)
- Subsequent runs in same sandbox are fast
- Consider keeping sandboxes alive with periodic pings for latency-sensitive apps

**Preview URLs not working:**
- Requires custom domain with wildcard DNS
- `.workers.dev` domains don't support preview URLs
- See [Cloudflare Docs](https://developers.cloudflare.com/sandbox/) for setup

---

## 8. Additional Resources

- [Cloudflare Sandbox SDK Docs](https://developers.cloudflare.com/sandbox/)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Supabase Docs](https://supabase.com/docs)
- [Example: AI Code Interpreter](https://github.com/cloudflare/sandbox-sdk/tree/main/examples/code-interpreter)

---

## Summary

This architecture provides a **production-ready, scalable AI agency system** with:

✅ **Serverless execution** - No servers to manage
✅ **Global edge performance** - Low latency worldwide
✅ **Secure isolation** - Each client's agents run in isolated containers
✅ **Cost-efficient** - Pay only for execution time
✅ **Developer-friendly** - TypeScript SDK with great DX
✅ **Single platform** - Cloudflare handles everything

**Next Steps:** Start with the [minimal example](https://github.com/cloudflare/sandbox-sdk/tree/main/examples/minimal), deploy it, then customize for your agency's specific workflows.
