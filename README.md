# School Management System — White-Label Edition
**School Management System — White-Label** · Category: System / Application
> Project profile and scope; this repository contains documentation only and does not include implementation source code.

## Project overview
A real White-Label school platform, deployed as a full standalone branded instance for each client school.

## Highlights
- Repeatable deployment template: separate application and database per school
- Bilingual Arabic/English with full RTL/LTR support via next-intl
- Academic, attendance, grades, and billing modules with role-based dashboards

## Role
Design and development of a multi-client school management platform with White-Label support, bilingual support, and academic and administrative modules.

## Technologies used
Next.js, TypeScript, Prisma, PostgreSQL, next-intl, Tailwind CSS, Zod

Details in [TECHSTACK.md](./TECHSTACK.md).

## Run with Docker

`docker compose up --build` starts PostgreSQL and the Next.js app on http://localhost:3000 (`DATABASE_URL` points at the compose database). The image build is tested in CI on every push (see the `docker` workflow).
