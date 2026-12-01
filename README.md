# Omid Rouhani

**Senior Full-Stack Engineer & Tech Lead**

I build web applications with a backend focus, from API design and relational data modeling through deployment. I have **10+ years of experience** and work mostly with **TypeScript, Node.js, NestJS, PostgreSQL, and Next.js**. My earlier backend work included C# and .NET.

[LinkedIn](https://www.linkedin.com/in/omid-rouhani/) | [Pinned projects](#pinned-projects)

## Selected work

- At **SimpleX**, I worked with a U.S.-based team to rebuild a legacy PHP learning platform serving **17,000 active customers**. I redesigned its schema, migrated **100,000+ records from MySQL to PostgreSQL** with integrity checks, and deployed the new application to production.
- At **Helpical**, I led **architecture and delivery** for a help desk and ticketing platform with SaaS and on-premises deployments. I introduced code review practices, mentored developers, and improved CI/CD with Docker and Kubernetes.
- At **ASPIANET**, I'm building scheduling, communications, and content tools for healthcare teams. Part of that work is developing **AI-assisted workflows** with typed tool calls and approval steps for staff.

## Pinned projects

### [SeatLab](https://github.com/omid-rouhani/seatlab)

SeatLab is a workshop booking case study. When two people try to book the last seat, a **conditional PostgreSQL update** ensures only one succeeds. If the client loses the response, it can **retry with the same key** and recover the original result without booking twice. The project includes a NestJS API, a Next.js app, revocable server-side sessions, and integration tests for concurrent requests and rollback.

[Architecture decisions](https://github.com/omid-rouhani/seatlab/blob/main/docs/architecture/decisions/README.md) | [Reservation code](https://github.com/omid-rouhani/seatlab/blob/main/apps/api/src/reservations/reservations.service.ts)

| Project | Focus |
| --- | --- |
| [Faraz SMS SDK](https://github.com/omid-rouhani/faraz-sms-sdk) | Node.js SDK for the Faraz SMS API, with TypeScript support. |
| [Adrian Blog Microservices](https://github.com/omid-rouhani/adrian-blog-micrservices) | Event-driven TypeScript services using NATS JetStream, Docker, and Kubernetes. |
| [Adrian Blog Backend](https://github.com/omid-rouhani/nestjs-adrian-blog) | NestJS backend with PostgreSQL, Redis caching, Bull queues, and S3 storage. |
| [MongoDB Backup to S3](https://github.com/omid-rouhani/mongodb-backup-s3) | Dockerized backups, retention, and restore for MongoDB with S3-compatible storage. |
| [PostgreSQL Backup to S3](https://github.com/omid-rouhani/postgres-backup-s3) | Backup and restore fork with support for PostgreSQL 17 and Docker Swarm secrets. |
