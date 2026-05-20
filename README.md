# AI-Finance-Tracker
AI Finance Tracker is a modern front-end web application built using React, designed to deliver a highly responsive and interactive user experience. It utilizes a scalable, component-driven architecture and is deployed live on Vercel, showcasing full end-to-end front-end development and modern deployment capabilities.

# Full Stack AI Fianace Platform with Next JS, Supabase, Tailwind, Prisma, Inngest, ArcJet, Shadcn UI 

1. Install Dependencies
npm install --legacy-peer-deps


2. Environment Configuration
Create a .env file in the root directory and populate it with the required keys:

DATABASE_URL=
DIRECT_URL=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding
GEMINI_API_KEY=
RESEND_API_KEY=
ARCJET_KEY=


3. Database Setup (Prisma)
Initialize the PostgreSQL tables defined in the schema:

npx prisma generate
npx prisma db push


4. Start Background Workers
In a separate terminal, initialize the Inngest local development server to handle cron jobs:

npx inngest-cli@latest dev


5. Run the Development Server

npm run dev
Navigate to http://localhost:3000 in your web browser.
