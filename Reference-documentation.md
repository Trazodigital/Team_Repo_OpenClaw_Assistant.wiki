# MCP Server Architecture

## What it is

An MCP server is a **small program** (typically Node.js) that runs locally on your machine and acts as a **translator** between AI tools and an external service.

```text
+----------------------------------------------------------+
|  Your Machine                                            |
|                                                          |
|  +------------+   stdio/HTTP    +-------------------+    |
|  | AI Tool    | <-------------> | MCP Server        |    |
|  | (Windsurf) |  JSON messages  | (Node.js process) |    |
|  +------------+                 +---------+---------+    |
|                                           |              |
+-------------------------------------------|---------------+
                                            | HTTPS
                                            v
                                +-----------------------+
                                | elearning-login.de    |
                                | WordPress + LearnDash |
                                | REST API              |
                                +-----------------------+
```

## What it does internally

The MCP server exposes **tools** (functions) that the AI can call. Each tool maps to one or more REST API calls:

```text
+-- MCP Server --------------------------------------------+
|                                                          |
|  Tool: "list_courses"                                    |
|    -> GET /wp-json/ldlms/v2/sfwd-courses                 |
|                                                          |
|  Tool: "get_user_progress"                               |
|    -> GET /wp-json/ldlms/v2/users/{id}/course-progress   |
|                                                          |
|  Tool: "create_course"                                   |
|    -> POST /wp-json/ldlms/v2/sfwd-courses                |
|                                                          |
|  Tool: "enroll_user"                                     |
|    -> POST /wp-json/ldlms/v2/sfwd-courses/{id}/users     |
|                                                          |
|  ... more tools ...                                      |
+----------------------------------------------------------+
```

## The flow step by step

```text
1. You say:     "List all courses"
                 |
                 v
2. AI decides:  "I should call the list_courses tool"
                 |
                 v
3. AI sends:    { "tool": "list_courses", "params": {} }
                 |
                 v
4. MCP Server:  Receives JSON, builds HTTP request
                 GET https://elearning-login.de/wp-json/ldlms/v2/sfwd-courses
                 Adds auth headers
                 Sends request
                 |
                 v
5. WordPress:   Returns JSON with course data
                 |
                 v
6. MCP Server:  Receives response, formats it, sends back to AI
                 |
                 v
7. AI says:     "You have 3 courses: Unterweisung, Safety Training, ..."
```

## What the MCP server handles for you

| Concern | How MCP handles it |
|---|---|
| **Authentication** | Stores API keys/credentials, adds auth headers automatically |
| **API complexity** | Wraps complex multi-step API calls into simple tool names |
| **Data formatting** | Converts raw JSON into structured data the AI can reason about |
| **Error handling** | Catches API errors and returns meaningful messages to the AI |
| **Security** | Credentials stay local, never sent to the AI model itself |

---

## OpenClaw

```text
WhatsApp ---+
Telegram ---+
Slack    ---+--> OpenClaw Gateway --> AI Model (Claude, GPT, DeepSeek)
Discord  ---+         |
iMessage ---+         |
                      +--> Tools, Memory, Sessions
                      +--> Multi-agent routing
                      +--> MCP servers (potentially!)
```

- **Purpose**: Personal AI assistant accessible from anywhere
- **Audience**: You (or your team) from any messaging app
- **Scope**: General-purpose — any task the AI model can handle

## Key difference

| Aspect | MCP Server | OpenClaw |
|---|---|---|
| **Analogy** | A screwdriver — one specific tool for one job | A toolbox with hands — picks the right tool and does the work |
| **Intelligence** | None — just passes data between AI and API | Has sessions, memory, multi-agent routing |
| **Channels** | Only IDE | WhatsApp, Telegram, Slack, Discord, web, etc. |
| **Persistence** | Stateless — dies when IDE closes | Always-on daemon, remembers conversations |
| **Can use MCP?** | It **is** an MCP server | It **could use** MCP servers as tools |

## How they could work together

This is the interesting part — they're **complementary**:

```text
You message on WhatsApp: "What's the course progress for user 5?"
       |
       v
  OpenClaw (always running)
       |
       v
  AI Model decides to call a tool
       |
       v
  LearnDash MCP Server
       |
       v
  GET /wp-json/ldlms/v2/users/5/course-progress
       |
       v
  OpenClaw sends you the answer on WhatsApp
```

OpenClaw could use the LearnDash MCP server as one of its tools, giving you the ability to manage your e-learning platform **from your phone** via WhatsApp or Telegram.

## Summary

- **MCP Server** = a **plugin** that gives AI access to one specific API
- **OpenClaw** = an **AI assistant platform** that can use multiple plugins and is reachable from chat apps

They exist at different levels of the stack. MCP is a building block; OpenClaw is a complete system that could incorporate MCP servers.
