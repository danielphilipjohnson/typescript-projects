# Full-Stack TypeScript: GraphQL Twitter Clone

A full-stack TypeScript monorepo built to learn end-to-end type safety: one GraphQL schema, shared types across client and server, and code generation keeping the contract honest.

The app is a Twitter-style feed: current user, suggestions, tweets, favourites, and mutations to create tweets and favourites.

## Architecture

- `client/` React frontend, built with Parcel
- `server/` GraphQL API server
- `shared/` shared TypeScript types and utilities used by both sides
- `schema.graphql` the single source of truth for the API contract
- Yarn workspaces tie the three packages together, with codegen scripts per package

## What this demonstrates

- Schema-first GraphQL design: Query and Mutation types, nested User, Tweet, Suggestion and stats types
- Shared types across the network boundary instead of duplicated interfaces
- Monorepo tooling: workspaces, concurrent build, test and codegen scripts
- Linting and formatting setup across packages with ESLint and Prettier

## Status

Learning project from 2022, brought up to spec as part of a repo upgrade programme. Dependencies are pinned to their original versions and have not been modernised yet. Next steps: update dependencies, deploy a live demo, add screenshots.

## Run it

```bash
yarn install
yarn dev
```

## About the author

Daniel Philip Johnson, senior frontend engineer moving into AI engineering, based in Truro, Cornwall, UK.
[GitHub profile](https://github.com/danielphilipjohnson) · [Website](https://danielphilipjohnson.com)
