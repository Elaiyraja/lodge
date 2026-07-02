# Security Guidelines

## Objective
Define and implement security best practices across the affiliate platform.

## Requirements
- Input validation and sanitization on all endpoints
- Rate limiting on auth and click-tracking endpoints
- HTTPS enforced, secure cookies, CSRF protection
- SQL injection / XSS prevention (Prisma parameterization, output encoding)
- Fraud detection for click/conversion abuse (IP throttling, duplicate detection)
- Secrets management via environment variables

## Deliverables
- Security middleware (helmet, rate-limiter)
- Fraud detection service
- Security checklist document
