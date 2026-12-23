# Noodle Seed

We build software for developers who want to connect AI assistants to the tools and data a business already uses.

## What do you want to build?

| | Start here | What you’ll try |
|---|---|---|
| A tool an AI assistant can call | [Noodle Core](https://github.com/NoodleSeed-com/noodle-core) | Define a tool in TypeScript. Compile it and serve it through the Model Context Protocol (MCP). |
| A customer assistant you host yourself | [Uno](https://github.com/NoodleSeed-com/uno#quick-start) | Give a pottery studio’s assistant an answer, ask a question and check the source. Try the first conversation without a model key. |

## Try one tool locally

The [Hello example](https://github.com/NoodleSeed-com/examples/blob/main/hello/src/server.ts) takes a name and returns a greeting. It needs no service credentials. With Git, Node.js 24 and npm installed, you can validate it locally.

```sh
git clone https://github.com/NoodleSeed-com/examples.git
cd examples/hello
npm install
npx noodle validate
npm test
```

The validator checks the app definition. The two tests check that the app exports a server and that the name is optional with a default of `world`. Try changing the default in `src/server.ts` and running them again.

## Go further

- [See how Core works](https://github.com/NoodleSeed-com/noodle-core/blob/main/docs/architecture.md) — from a TypeScript file to a running service.
- [Build your first assistant in Uno](https://github.com/NoodleSeed-com/uno#your-first-assistant) — test a private draft before sharing it with visitors.
- [Install a coding agent plugin](https://github.com/NoodleSeed-com/plugins#install) — build and validate a Noodle app from your editor.

[Core support](https://github.com/NoodleSeed-com/noodle-core/blob/main/SUPPORT.md) · [Uno issues](https://github.com/NoodleSeed-com/uno/issues) · [Noodle Seed](https://www.noodleseed.com/)
