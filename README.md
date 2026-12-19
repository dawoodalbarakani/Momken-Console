# Momken Console

**The operator console for Momken Platform.**

Momken Console is the React + Vite operator interface for configuring and operating Momken identity, access, integrations, API authorization, and agent services. It is derived from [Wacht Console](https://github.com/wacht-platform/console) and is maintained as a separate frontend component.

## Product surfaces

- Authentication and identity provider configuration.
- Organizations, workspaces, roles, and permissions.
- API clients, keys, OAuth applications, and gateway controls.
- Webhook applications, endpoints, and delivery monitoring.
- Agent definitions, tools, schedules, approvals, and execution history.
- Deployment configuration, usage, audit trails, and operational health.

## Architecture

Momken Console connects to the Momken control-plane API. The complete platform is split into independently maintained repositories:

- [Momken Platform](https://github.com/dawoodalbarakani/Momken-Platform) — Rust control plane, APIs, gateway, workers, and agent runtime.
- [Momken Frontend API](https://github.com/dawoodalbarakani/Momken-Frontend-API) — Go customer-facing runtime API.
- [Momken React SDK](https://github.com/dawoodalbarakani/Momken-React-SDK) — client components and framework adapters.

## Technology

This repository retains the upstream React 19, Vite, TypeScript, Tailwind CSS, and component-library stack. The existing Wacht SDK integration is retained during the first compatibility phase and will be migrated to Momken package names in a coordinated change.

## Development

```bash
pnpm install
pnpm dev
pnpm build
pnpm lint
```

The initial Momken CI gate checks the production build. The inherited upstream source currently reports existing ESLint errors; lint cleanup will be handled as a separate code-quality task rather than hidden in the branding change.

Configure the API base URL and public client configuration through the Vite environment variables. Do not place server-side secrets in `VITE_*` variables; they are exposed to the browser bundle.

## Attribution and license

This project is derived from **Wacht Console**. Preserve upstream notices and identify Momken modifications.

Licensed under **GNU Affero General Public License v3.0 only (AGPL-3.0-only)**. See [LICENSE.md](./LICENSE.md).
