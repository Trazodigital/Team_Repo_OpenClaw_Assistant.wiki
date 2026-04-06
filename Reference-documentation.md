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
                    
                        
