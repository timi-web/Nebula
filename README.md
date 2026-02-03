# Nebula

Nebula is a full-stack platform for managing project obligations between contractors and clients. It treats every obligation as an Item with a clear owner, counterparty, and confirmation workflow, making the platform the single source of truth for commitments.

## Current Status

This repository contains the initial project scaffold and will be expanded to the full Next.js + tRPC + Prisma stack described in the technical specification.

## Planned Architecture

- **Frontend:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, shadcn/ui
- **API:** tRPC
- **Auth:** NextAuth.js (credentials + OAuth providers)
- **Database:** PostgreSQL via Prisma
- **Queues/Cache:** Redis + BullMQ
- **Storage:** S3-compatible storage
- **AI:** OpenAI API for document parsing
- **Blockchain:** Polygon anchoring via ethers.js

## Next Steps

1. Initialize the Next.js application with TypeScript and Tailwind CSS.
2. Add Prisma schema and migrations for core data models.
3. Build the authentication flow and base layout.
4. Implement Item workflows and dashboard components.

