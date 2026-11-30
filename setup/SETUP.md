# Make the 3D Agents Work for Real

**What we are building:** one n8n workflow that becomes the "brain" of every 3D character. When you give Nova, Kavi, Vex or any agent a task in the office, it thinks with Claude, uses its own knowledge modules, and replies in the chat. Posts go to you for approval before publishing.

## How it works

```
You type a task to Nova in the 3D office
        ↓  (office sends: agent name, role, skill brain, persona, task, chat history)
n8n Webhook
        ↓
Build Agent Prompt  →  loads Nova's knowledge modules from this GitHub repo
        ↓               (SM-01 algorithms + CW-02 captions)
Ask Claude          →  Claude writes the reply as Nova
        ↓
Format Reply        →  "done" or "needs approval" (for posts / WhatsApp)
        ↓
Reply to Office     →  answer appears in Nova's chat, with an Approve button for posts
        ↓  (you tap Approve)
Publish Approved Post → posts to your Facebook Page (optional)
```

## Stack
- **The office:** `index.html` (already built, already live on GitHub Pages)
- **n8n:** n8n Cloud (easiest) or self-hosted
- **Claude API:** an API key from console.anthropic.com
- **Knowledge:** the `virtual-office-knowledge-library/` folder in this repo (loaded automatically)

## Which agent uses which knowledge

| Agent | Skill brain | Knowledge modules loaded |
|---|---|---|
| Aria (Reception) | general | OPS-01, SM-02 |
| Leo (Studio Producer) | studio | CW-03, AI-01, VE-01 |
| Vex (Video Editor) | video | VE-01, VE-02 |
| Kavi (Script Writer) | script | CW-01, CW-03 |
| Hook (Content Strategist) | strategist | SM-02, SM-01, CW-01 |
| Nova (Social Media) | social | SM-01, CW-02 |
| Amaya (Content Writer) | content | CW-02, CW-01 |
| Pixel (Designer) | design | DS-01, AI-01 |
| Ravi (Leads & WhatsApp) | leads | DM-02 |
| Atlas (Analytics) | analytics | DM-01, SM-01 |
| Bean (Barista) | barista | none, just vibes ☕ |

Add a new module to the library, then add its ID to the agent's list in the **Build Agent Prompt** node. The agent learns it instantly.

---

## Step-by-step setup (about 20 minutes)

### Step 1: Get a Claude API key
1. Go to **console.anthropic.com** and sign in.
2. Add billing (pay as you go; a typical agent reply costs a few cents).
3. Go to **API Keys → Create Key**. Copy it and keep it private.

### Step 2: Import the workflow into n8n
1. Open n8n and click **Create workflow**.
2. Click the **⋯** menu (top right), then **Import from file**.
3. Choose `setup/n8n-agent-brain.json` from this repo.
4. You'll see 7 nodes: Office Webhook → Build Agent Prompt → Approval click? → Ask Claude → Format Reply → Reply to Office (plus Publish Approved Post).

### Step 3: Connect your Claude key
1. Open the **Ask Claude** node.
2. Under **Credential for Header Auth**, choose **Create new credential**.
3. Set **Name** to `x-api-key` and **Value** to your Claude API key.
4. Save it as "Anthropic API key".

### Step 4: Turn it on
1. Click **Save**, then toggle the workflow to **Active**.
2. Open the **Office Webhook** node and copy the **Production URL**. It looks like `https://YOUR-N8N/webhook/agent-brain`.

### Step 5: Connect the office
1. Open your office: https://acmaischool-ops.github.io/virtual-workspace/
2. Click **Admin → AI & Webhooks**.
3. Paste the URL into **Brain webhook**, then save.
4. Every agent now uses the real brain. To give one agent its own workflow, paste a different URL next to that agent's name instead.

### Step 6: Test it
1. Walk to **Kavi** (Script Room) and press **E**.
2. Type: `Write 3 hooks for a Dubai construction jobs reel, Sinhala + English`
3. You should see "Thinking with the AI brain", then Kavi's real answer.
4. Walk to **Nova** and type: `Write a Facebook post for this week's Dubai vacancies`
5. Nova replies with a preview and **Approve / Reject** buttons.

### Step 7 (optional): Publish approved posts to Facebook
1. Open the **Publish Approved Post** node.
2. Fill in `FB_PAGE_ID` and `FB_PAGE_TOKEN` (a long-lived Page access token from Meta's Graph API Explorer).
3. Save. Now when you tap **Approve** on Nova's post, it goes live on your Page.

> ⚠ Keep your n8n workflow private. Tokens live in n8n, never in `index.html` or this repo.

---

## Make each agent feel like a real person

In **Admin → Staff → Edit**, use the **Persona / instructions** box. It's sent to Claude with every task. Examples:

- **Nova:** `Energetic Gen Z social media manager. Thinks in hooks and trends. Always suggests the best posting time for Sri Lanka. Ends with one clear next step.`
- **Ravi:** `Calm, polite lead closer. Replies to leads in the language they used (Sinhala, Tamil or English). Always asks one qualifying question. Never promises visas or salaries that aren't in the brief.`
- **Atlas:** `Data-first. Asks for numbers if missing. Gives 3 actions max, each with expected impact. No fluff.`
- **Vex:** `Senior editor. Gives exact timestamps, cut lists and retention fixes. Thinks in 2-3 second pattern interrupts.`

---

## Example output

**You → Kavi:** `3 hooks for a Dubai construction jobs reel`

**Kavi:**
```
🔥 3 hooks for Dubai construction jobs:

1. "Dubai job එකකට යන්න කලින් මේක බලන්න." (Watch this before you go for a Dubai job.)
2. "Free visa + accommodation. No hidden fees. Here's the catch 👇"
3. "Rs. 300,000 lost to a fake agent. Don't be next."

Make them hit:
• Text hook on screen in the first second (3-6 words)
• Cut or zoom every 2-3 seconds
• CTA: WhatsApp "DUBAI" to [PHONE NUMBER]

Next: send to Vex for the edit plan.
```
(Have a native speaker check the Sinhala before posting.)

---

## Next phases (to make it fully "real office")

| Phase | What it adds | How |
|---|---|---|
| ✅ 1 | Agents think with Claude + knowledge library | This workflow |
| 2 | Real publishing: FB done; Instagram, TikTok via n8n nodes or a scheduler (Buffer/Metricool) | Extend **Publish Approved Post** |
| 3 | Ravi handles real WhatsApp leads | WATI webhook → n8n → Claude (Ravi's brain) → WATI reply, with human approval for first messages |
| 4 | Shared office: staff logins, shared task board, live presence | Supabase (auth + tasks table + realtime) wired into `index.html` |
| 5 | Agents talk to each other (Kavi → Vex → Nova handoffs) | n8n sub-workflows: each agent's output becomes the next agent's task |

### Copy-paste prompt to build Phase 4 with Claude

```
ROLE: You are a senior full-stack engineer who ships fast MVPs.

CONTEXT: I have a single-file 3D virtual office (index.html, Three.js r160) where AI agents
work as 3D characters. Tasks are sent to an n8n webhook. Everything is stored in the browser
today. Repo: github.com/acmaischool-ops/virtual-workspace

GOAL: Turn it into a shared multi-user office using Supabase:
1. Staff login (email magic link) with roles: admin, staff.
2. A "tasks" table (id, agent_id, created_by, text, status, result, caption, platforms,
   created_at) that replaces the in-browser task list. Every staff member sees the same tasks.
3. Realtime: when anyone gives a task or approves a post, all open offices update live.
4. Presence: show other logged-in staff as avatars walking in the office.
5. Keep the existing webhook format exactly the same so my n8n brain keeps working.

RULES:
- Keep it a single index.html plus one SQL file for Supabase (tables + RLS policies).
- Beginner friendly: explain each Supabase step in simple words before the code.
- No secrets in the HTML except the Supabase anon key.
- Do not break existing features (rooms, meetings, coffee, admin panel, results wall).

OUTPUT FORMAT:
1. What we are building (1 line)
2. Supabase setup steps (numbered, simple)
3. schema.sql (tables + RLS)
4. The exact code changes to index.html (full new functions, clearly marked)
5. How to test with 2 browsers
6. Example: what staff see after logging in
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent says "Sent to n8n workflow" then an error | Workflow not **Active**, or you pasted the Test URL. Use the **Production URL** |
| CORS / "Failed to fetch" in the browser | In **Office Webhook → Options**, make sure **Allowed Origins** is `*` (it's set in the import) |
| "Claude API error: authentication" | Credential name must be exactly `x-api-key` with your key as the value |
| "Claude API error: model" | Update `model` in **Build Agent Prompt** to a current model name from docs.claude.com |
| Replies are slow (10–30s) | Normal for long tasks. Use shorter tasks, or lower `max_tokens` |
| Agent ignores knowledge | Check the module file names in **Build Agent Prompt** match the repo |
| Facebook post fails | Token expired or missing `pages_manage_posts` permission. Generate a new long-lived Page token |
