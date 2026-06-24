# Resonance AI

### AI-Powered Voice Generation & Voice Cloning SaaS Platform

Resonance AI is a production-ready full-stack voice generation platform inspired by modern AI speech services such as ElevenLabs. The platform enables users to generate realistic text-to-speech audio, create custom voice clones, manage voice libraries, and securely store generated audio using cloud infrastructure.

Built using Next.js 16, React 19, TypeScript, PostgreSQL, Prisma, Clerk Authentication, Cloudflare R2, and Chatterbox TTS.

---

## Features

### Text-to-Speech Generation

* Generate high-quality speech from text
* Adjustable speech parameters

  * Creativity
  * Variety
  * Expression
  * Flow
* Realistic AI voice synthesis powered by Chatterbox TTS

### Voice Cloning

* Upload custom voice samples
* Record voice directly in browser
* Zero-shot voice cloning
* Personal voice library management

### Audio Playback Experience

* Interactive waveform visualization
* Play, pause, seek, and replay controls
* Audio downloads
* Generation history tracking

### Multi-Tenant Workspace Support

* Organization-based workspaces
* Team collaboration support
* Secure user isolation

### Billing & Subscription Management

* Subscription plans
* Usage-based metering
* Premium feature restrictions
* Character generation tracking
* Voice creation tracking

### Monitoring & Reliability

* Production-grade error tracking
* Application monitoring using Sentry
* Health and performance tracking

### Secure Cloud Storage

* Audio file persistence using Cloudflare R2
* Secure media delivery
* Scalable object storage

---

# Technology Stack

## Frontend

* Next.js 16
* React 19
* TypeScript
* Tailwind CSS v4
* shadcn/ui
* WaveSurfer.js

## Backend

* Node.js
* tRPC
* Next.js App Router
* Server Actions

## Database

* PostgreSQL
* Prisma ORM

## Authentication & Authorization

* Clerk Authentication
* Clerk Organizations
* Role-Based Access Control

## AI & Machine Learning

* Chatterbox TTS
* Voice Cloning Pipeline
* Serverless GPU Inference

## Storage

* Cloudflare R2

## Billing

* Polar
* Usage-Based Metering
* Subscription Management

## Infrastructure & Deployment

* Railway
* Docker

## Monitoring

* Sentry

---

# Why Cloudflare R2?

Cloudflare R2 is used for storing generated audio and voice samples because it provides:

* S3-compatible object storage
* Cost-efficient media storage
* Global scalability
* Reliable audio delivery
* Reduced storage and transfer costs

---

# How Private Audio Files Are Secured

Audio assets are protected using:

* Private cloud storage buckets
* Authenticated API access
* Temporary signed URLs
* Organization-level access control
* Role-based permissions

This ensures only authorized users can access generated audio files.

---

# Waveform Visualization

The platform uses WaveSurfer.js to create an interactive waveform representation of audio.

Benefits include:

* Visual playback tracking
* Click-to-seek navigation
* Better listening experience
* Professional audio player interface

---

# System Architecture

```text
User
  │
  ▼
Next.js Frontend
  │
  ▼
tRPC API Layer
  │
  ▼
Business Logic
  │
  ▼
Prisma ORM
  │
  ▼
PostgreSQL Database

          │
          ▼

Cloudflare R2 Storage

          │
          ▼

Chatterbox TTS Engine
(Serverless GPU Inference)
```

---

# Project Structure

```text
src/
├── app/
│   ├── (dashboard)/
│   ├── api/
│   │   ├── audio/
│   │   └── trpc/
│   ├── voices/
│   ├── org-selection/
│   ├── sign-in/
│   └── sign-up/
│
├── components/
│
├── features/
│   ├── dashboard/
│   ├── text-to-speech/
│   ├── voices/
│   └── billing/
│
├── hooks/
│
├── lib/
│
├── trpc/
│   ├── routers/
│   ├── client.tsx
│   └── server.tsx
│
└── types/
```

---

# Getting Started

## Prerequisites

* Node.js 20+
* PostgreSQL Database
* Clerk Account
* Cloudflare R2 Bucket
* Modal Account
* Polar Account

## Installation

```bash
git clone https://github.com/Divyanshupanwar/Resonance.git

cd Resonance

npm install
```

## Environment Variables

```bash
cp .env.example .env
```

Configure all required credentials for:

* PostgreSQL
* Clerk
* Cloudflare R2
* Modal
* Polar
* Sentry

## Database Setup

```bash
npx prisma migrate deploy
```

## Seed Initial Voices

```bash
npx prisma db seed
```

## Run Development Server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

---

# Available Scripts

| Command          | Description               |
| ---------------- | ------------------------- |
| npm run dev      | Start development server  |
| npm run build    | Create production build   |
| npm run start    | Run production build      |
| npm run lint     | Lint project              |
| npm run sync-api | Sync Chatterbox API types |

---

# Key Learning Outcomes

* Building AI-powered SaaS applications
* Voice generation systems
* Voice cloning workflows
* Type-safe APIs with tRPC
* Authentication and multi-tenancy
* Cloud storage integration
* Database design with Prisma
* Subscription billing systems
* Production monitoring and observability
* Full-stack application deployment

---

# Author

**Divyanshu Panwar**

GitHub: https://github.com/Divyanshupanwar

---

# License

This project is intended for educational, research, and learning purposes.
