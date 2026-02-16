## How it works

Pick a book, start a conversation. The AI has context about the book's plot, characters, and themes — so you can ask questions, debate interpretations, or get summaries without spoilers.

### Features

- **Book-aware AI chat** — responses are grounded in the actual text
- **Persistent history** — pick up conversations where you left off
- **Real-time streaming** — responses appear token-by-token, not in one big block
- **Multi-user support** — each user has their own chat history and book list

### Architecture

The backend is a Go API server that manages sessions and proxies OpenAI calls with injected book context. The frontend is Next.js with server components for the book list and client components for the chat interface. PostgreSQL stores users, books, and conversation history. Everything runs in Docker Compose for easy local development.
