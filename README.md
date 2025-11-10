# Test AppZap

An AI-powered code generation and sandbox execution platform built with Next.js, supporting multiple AI providers and sandbox environments.

## Features

- 🤖 **Multiple AI Providers**: OpenAI, Anthropic Claude, Google Gemini, Groq
- 🏗️ **Sandbox Environments**: E2B and Vercel Sandbox support with provider abstraction
- ⚡ **Real-time Code Generation**: Stream AI-generated code with live updates
- 🎨 **Vite + React + Tailwind**: Modern development stack
- 🔄 **Hot Module Replacement**: Instant preview of changes
- 📦 **Smart Package Detection**: Automatic npm package installation
- 🎯 **Targeted Edits**: AI-powered search and surgical code modifications
- 🚀 **Morph Fast Apply**: Optional integration for lightning-fast code edits

## Architecture

### AI Provider Support
- OpenAI (GPT-5)
- Anthropic (Claude Sonnet 4)
- Google (Gemini 2.0 Flash)
- Groq (Kimi K2, Llama models)

### Sandbox Provider Abstraction
Built with a clean provider pattern for easy sandbox swapping:
- **E2B**: Full Linux environment with Python support
- **Vercel Sandbox**: Fast Node.js environments
- **Extensible**: Easy to add StackBlitz, CodeSandbox, Replit, etc.

### Key Components
- `lib/sandbox/`: Provider abstraction layer
- `app/api/generate-ai-code-stream/`: AI code generation endpoint
- `app/api/apply-ai-code-stream/`: Code application with streaming
- `app/api/analyze-edit-intent/`: Smart edit detection
- `lib/morph-fast-apply.ts`: Fast code editing with Morph API

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or pnpm

### Installation

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
```

### Environment Variables

```bash
# AI Providers (at least one required)
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
GEMINI_API_KEY=your_gemini_key
GROQ_API_KEY=your_groq_key

# Sandbox Provider (choose one)
SANDBOX_PROVIDER=e2b  # or 'vercel'

# E2B (if using E2B sandbox)
E2B_API_KEY=your_e2b_key

# Vercel Sandbox (if using Vercel)
VERCEL_TOKEN=your_vercel_token
VERCEL_TEAM_ID=your_team_id
VERCEL_PROJECT_ID=your_project_id

# Optional: Morph API for fast edits
MORPH_API_KEY=your_morph_key

# Optional: AI Gateway
AI_GATEWAY_API_KEY=your_gateway_key

# Firecrawl (for web scraping)
FIRECRAWL_API_KEY=your_firecrawl_key

# Supabase (for authentication)
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Development

```bash
# Run development server
npm run dev

# Open http://localhost:3000
```

### Build

```bash
# Production build
npm run build

# Start production server
npm start
```

## Configuration

Edit `config/app.config.ts` to customize:
- Sandbox timeouts and settings
- AI model defaults
- Package installation behavior
- UI preferences

## How It Works

1. **User Input**: Describe what you want to build
2. **AI Generation**: AI generates complete React components with Tailwind CSS
3. **Sandbox Creation**: Spins up isolated environment (E2B or Vercel)
4. **Code Application**: Writes files, installs packages, starts dev server
5. **Live Preview**: Real-time preview with HMR

### Edit Mode
For existing apps:
1. **Intent Analysis**: AI analyzes what needs to change
2. **Agentic Search**: Finds exact code location using search terms
3. **Targeted Edit**: Modifies only the necessary code
4. **Fast Apply**: Optional Morph API for instant edits

## Adding a New Sandbox Provider

1. Create `lib/sandbox/providers/your-provider.ts`:
```typescript
export class YourProvider extends SandboxProvider {
  // Implement abstract methods
}
```

2. Register in `lib/sandbox/factory.ts`:
```typescript
case 'yourprovider':
  return new YourProvider(config);
```

3. Update `lib/sandbox/types.ts` with new provider type

4. Set `SANDBOX_PROVIDER=yourprovider` in `.env`

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **AI SDK**: Vercel AI SDK
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI, shadcn/ui
- **State**: Jotai
- **Auth**: Supabase
- **Animation**: Framer Motion
- **Code Highlighting**: React Syntax Highlighter
- **Build Tool**: Vite (for sandboxes)

## Project Structure

```
├── app/
│   ├── api/              # API routes
│   │   ├── generate-ai-code-stream/
│   │   ├── apply-ai-code-stream/
│   │   └── analyze-edit-intent/
│   ├── builder/          # Main builder UI
│   └── generation/       # Generation UI
├── lib/
│   ├── sandbox/          # Sandbox abstraction
│   │   ├── providers/    # E2B, Vercel providers
│   │   ├── factory.ts    # Provider factory
│   │   └── types.ts      # Interfaces
│   ├── context-selector.ts
│   ├── edit-intent-analyzer.ts
│   └── morph-fast-apply.ts
├── components/           # React components
├── config/              # App configuration
└── types/               # TypeScript types
```

## Contributing

Contributions welcome! Please open an issue or PR.

## License

MIT

## Credits

Built with ❤️ using open-source tools and AI models.
