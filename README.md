# ask-my-agent

A professional AI agent that will answer questions from hiring managers and other interested parties on my work experience and other relevant areas.

Built with [Next.js](https://nextjs.org) and the [Vercel AI SDK](https://sdk.vercel.ai), deployed on [Vercel](https://vercel.com).

## Getting Started

1. Clone the repository and install dependencies:

```bash
npm install
```

2. Create a `.env.local` file by copying the example and filling in your OpenAI API key:

```bash
cp .env.example .env.local
```

3. Update `lib/system-prompt.ts` with your own work experience and background.

4. Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the chat interface.

## Deploying to Vercel

1. Push the repository to GitHub.
2. Import the project in [Vercel](https://vercel.com/new).
3. Set the `OPENAI_API_KEY` environment variable in the Vercel project settings.
4. Deploy.

## Customizing the Agent

Edit `lib/system-prompt.ts` to replace the placeholder work experience with your own background. The system prompt is what guides the AI to answer questions accurately about you.

