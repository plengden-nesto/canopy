# Non-Functional Requirements — Engineering Notes

## Performance
- Board must load < 1.5s even with 50 cards
- Real-time card updates (all participants see new cards immediately)
- Target: 200 concurrent users in a retro session

## Security
- Cards anonymous to other participants during collection phase
- Facilitator can see who wrote what (audit trail), participants cannot
- SSO support (Google Workspace, GitHub)
- SOC 2 Type I target (Year 1)

## Availability
- 99.5% uptime SLA (not 99.9% — small team, realistic target)
- Read-heavy workload; writes are bursty during retros

## Scalability
- Multi-tenant from day 1 (workspace isolation)
- 10,000 teams target at 18 months

## Tech Preferences (from founding team)
- TypeScript everywhere
- React frontend
- Node.js backend (NestJS preferred)
- PostgreSQL
- Redis for real-time / sessions
- WebSockets for live board updates
- Vercel or Railway for hosting (small team ops preference)

# Save all three files to docs/research/
git add docs/research/
git commit -m "docs: add user research, competitive analysis, NFR notes"
