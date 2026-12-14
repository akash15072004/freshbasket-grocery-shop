# DUKAANGRID Marketplace

This repository contains the existing DUKAANGRID marketplace application.

## Architecture
- One React/Vite frontend with separate `/customer/*` and `/staff/*` route groups.
- One Express/TypeScript backend.
- One existing MongoDB database and existing Mongoose models.
- Existing order, inventory, payment, delivery, refund and replacement workflows are retained.

## Portal entry points
- Customer login: `/customer/login`
- Customer registration: `/customer/register`
- Customer home: `/customer/home`
- Staff login: `/staff/login`
- Staff dashboards: `/admin/dashboard`, `/delivery/dashboard`, `/customer-care/dashboard`, `/finance/manager`, `/finance/executive`

Legacy customer and staff routes are retained for compatibility. `/login` redirects to the customer login page.

## Authentication changes
- Dedicated backend endpoints: `/api/auth/customer/login` and `/api/auth/staff/login`.
- Customer endpoint accepts only `customer` accounts.
- Staff endpoint rejects `customer` accounts and accepts the server-assigned staff role.
- Staff login accepts email, username or employee ID.
- The legacy `/api/auth/login` endpoint remains for backward compatibility.
- Customer registration continues to assign the `customer` role on the server.

## Existing technical identifiers intentionally retained
The Android application ID and Firebase project configuration remain unchanged to avoid breaking existing installed Android builds, Firebase messaging and the current backend integration. These are provider/deployment identifiers, not customer-facing brand labels. Changing them requires a coordinated Firebase and Android release migration.

## Validation
The frontend build was attempted in the packaging environment but could not complete because the supplied dependency installation was incomplete (missing TypeScript type packages). Run `npm ci` in `client` and `server`, then `npm run build` in each folder in the deployment environment. No production deployment or live database migration was performed by this archive preparation.
