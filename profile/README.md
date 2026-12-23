# [Uno](https://github.com/NoodleSeed-com/uno) · A self-hosted AI assistant by Noodle Seed

Give Uno your FAQs and product guides. Check the sources behind each reply and test changes privately before publishing the assistant on your website.

**[Run Uno locally](https://github.com/NoodleSeed-com/uno#quick-start)** · [Deploy to a server](https://github.com/NoodleSeed-com/uno/blob/main/docs/cloud.md) · [Explore the architecture](https://github.com/NoodleSeed-com/uno#how-it-works)

## Try Uno with a pottery studio

[Set up Willow Studio](https://github.com/NoodleSeed-com/uno#your-first-assistant), a fictional pottery school. Ask “What should I bring to class?” and check which part of the class guide Uno used. Change the answer in a draft and try again. You can run the first conversation without a model key or cloud account.

## Build tools with Noodle Core

[Noodle Core](https://github.com/NoodleSeed-com/noodle-core) is our TypeScript SDK, compiler and runtime. Define a tool in TypeScript, compile it and serve it through the Model Context Protocol (MCP).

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
- [Install a coding agent plugin](https://github.com/NoodleSeed-com/plugins#install) — build and validate a Noodle app from your editor.

[Uno issues](https://github.com/NoodleSeed-com/uno/issues) · [Core support](https://github.com/NoodleSeed-com/noodle-core/blob/main/SUPPORT.md) · [Noodle Seed](https://www.noodleseed.com/)
