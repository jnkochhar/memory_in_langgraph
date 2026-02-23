# Memory in LangGraph: Short-Term & Long-Term

LangGraph provides two types of memory:

- **Short-Term Memory (Checkpointer)**
- **Long-Term Memory (Store)**

They solve different problems and are designed to work together.

---

## 🧠 Short-Term Memory (Checkpointer)

**Scope:** Per thread (conversation-level)  
**Key:** `thread_id`  
**Lifetime:** Only for that conversation  

### What it stores
- Conversation history  
- Intermediate agent state  
- Tool outputs  
- Planner / executor steps  

### Use it when
- You need chat continuity
- You are building multi-step agents
- You want workflow resume/retry support
- You need state persistence within a conversation

**Mental model:**  
> "What happened in this conversation?"

---

## 💾 Long-Term Memory (Store)

**Scope:** Cross-thread (persistent memory)  
**Key:** Custom namespace (e.g., `("users", user_id)`)  
**Lifetime:** Permanent (until deleted)

### What it stores
- User profiles
- Preferences
- Knowledge base
- Cached tool results
- Application-level data

### Use it when
- You need personalization
- You want memory across sessions
- You store structured knowledge
- You build AI copilots or assistants

**Mental model:**  
> "What should the system remember across conversations?"

---

## 🔍 Key Differences

| Feature | Short-Term Memory (Checkpointer) | Long-Term Memory (Store) |
|--------|----------------------------------|----------------------------|
| Scope | Thread-level | Persistent / Cross-thread |
| Key | `thread_id` | Custom keys (e.g., user_id) |
| Lifetime | Conversation duration | Until explicitly deleted |
| Access | Automatic | Manual (`get()` / `put()`) |
| Purpose | Execution memory | Knowledge memory |
| Shared across threads | ❌ No | ✅ Yes |

---

## 🏗 Recommended Usage

Most real-world LangGraph applications use **both**:

- **Checkpointer → Conversation continuity**
- **Store → Persistent knowledge & personalization**

Together they enable intelligent, stateful AI agents.

## 🧠 Agent Memory Comparison

| Memory Setup | 📌 Typical Behavior | 🔄 Remembers Previous Messages | 👤 Remembers User Info (Name, Preferences) | 🧵 Works Across Threads | ✅ When to Use |
|------------|---------------------------------|--------------------------------------------|-------------------------|--------------------|---------------|
| ❌ **No Memory** | Every agent call starts fresh with no knowledge of past messages or users | ❌ No | ❌ No | ❌ No | Simple stateless tools or one-shot queries |
| 🧵 **Short-Term Only**<br>(Checkpointer) | Agent remembers the conversation history only inside one thread, but forgets everything in a new conversation | ✅ Yes (within same thread) | ❌ No explicit user info saved | ❌ No | Chatbots and multi-step workflows |
| 💾 **Long-Term Only**<br>(Store) | Agent remembers stored user details like name and preferences across conversations, but does not remember past messages | ❌ No conversation history | ✅ Yes (explicitly saved info) | ✅ Yes | Personalization and user profiles |
| 🧠 **Short-Term + Long-Term** | Agent remembers conversation context and persistent user information like preferences and profile data | ✅ Yes (within thread) | ✅ Yes (stored info) | ✅ Yes | Production-grade AI assistants |