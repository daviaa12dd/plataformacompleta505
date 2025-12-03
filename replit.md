# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing.

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation and progress tracking.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache, with intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for compliance reports with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system monitors CPF compliance status changes in Supabase Master and updates WhatsApp lead labels (e.g., "CPF aprovado", "CPF reprovado").
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes.
-   **Revendedora Feature Export System:** Comprehensive export configuration for the revendedora feature module, including all admin, reseller, and public pages, hooks, components, services, contexts, and layouts.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## External Dependencies
-   **Supabase PostgreSQL:** Main database and authentication service.
-   **Evolution API:** For WhatsApp Business integration.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries (optional, configurable via UI).
-   **Google Calendar API:** For synchronizing calendar events (optional, configurable via UI).
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks (optional, configurable via UI).
-   **Redis (e.g., Upstash):** Recommended for caching (currently using in-memory cache, optional, configurable via UI).
-   **Sentry:** For error monitoring and reporting (optional, configurable via UI).
-   **Resend:** For email delivery services (optional, configurable via UI).
-   **Fabric.js:** Used for the Canva-style label designer.
-   **PDFKit + bwip-js:** For server-side PDF generation with barcodes/QR codes for printing.
-   **Tailwind CSS, Radix UI, Shadcn/ui:** Frontend styling and UI components.
-   **React Query (TanStack), React Router DOM, Wouter:** Frontend state management and routing.

## Recent Changes (December 2025)

### Replit Environment Setup
-   **Database:** Local PostgreSQL (Neon-backed) with 63 tables fully synchronized
-   **Supabase Integration:** Connected to external Supabase instance with 12/12 tables accessible (workspace, forms, products, files, dashboard)
-   **Environment Variables:** VITE_DEFAULT_TENANT_ID set to "system" for default tenant access
-   **Authentication:** JWT_SECRET configured via Replit Secrets

### Data Synchronization
-   **FormSubmissionPoller:** Syncs form submissions from external Supabase to local PostgreSQL every 2 minutes
-   **CPFPoller:** Monitors CPF compliance status changes and updates lead pipeline stages every 3 minutes
-   **Lead Pipeline:** 13 leads synced across pipeline stages (10 approved, 2 rejected, 1 CPF rejected)
-   **State Files:** Poller state tracked in `data/form_submission_poller_state.json` and `data/cpf_poller_state.json`

### UI Fixes
-   **Kanban Column Titles:** Changed text color from white to black for better visibility on colored column backgrounds

### Configuration Notes
-   **Default Tenant:** System uses 'system' as the default tenant ID for unauthenticated access
-   **Multi-tenant Mode:** Open access mode enabled (authentication disabled for development)
-   **Workflow:** Single workflow "Start application" running on port 5000 with Vite HMR