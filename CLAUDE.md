# CLAUDE.md - VoteWar

This file provides guidance to Claude Code when working on the VoteWar project.

## Project Overview

**VoteWar** - A radical experiment in governance and economics where everything is fungible. Players buy/sell shares, spend turns, and vote on the rules of the game itself. Time, money, votes, and rules can all be exchanged, creating a dynamic political/economic strategy game.

**Core Innovation**: What happens when all resources—including the game's rules—become tradeable commodities?

## Quick Reference

- **Tech**: Next.js 15, React 18, InstantDB, Bun, Tailwind CSS 4
- **Deploy**: Cloudflare Pages
- **URL**: https://votewar.quarterly.systems (planned)
- **Cost**: $0/month (Cloudflare + InstantDB free tiers)

## Game Mechanics Summary

### Everything is Fungible
- **Time → Money**: Spend turns to earn cash
- **Money → Proposals**: Pay to submit votes
- **Shares → Voting Power**: Holdings determine influence
- **Votes → Rules**: Change any aspect of the game
- **Rules → Everything**: Rules affect all systems

### Three Core Systems
1. **Market**: Buy/sell shares, track portfolio, real-time prices
2. **Voting**: Create proposals, cast votes, change rules
3. **Actions**: Spend turns to earn money, whip votes, create proposals

### Key Features
- **Share-Based Voting**: Voting power determined by share ownership (stakeholder model)
- **Vote on Everything**: Economic rules, governance rules, game mechanics, win conditions
- **Player-Voted End**: Players vote on when/how game ends and who wins
- **Real-Time Multiplayer**: InstantDB provides instant updates across all clients
- **Immutable Ledger**: All transactions and votes permanently recorded

## Quick Start

```bash
cd /Users/kmikeym/Projects/VoteWar

# Initial setup (do this once)
bun create next-app . --typescript --tailwind --app --bun
bun add @instantdb/react framer-motion lucide-react recharts

# Setup InstantDB
# 1. Create app at https://instantdb.com/dash
# 2. Copy app ID to .env.local
# 3. Create instant.schema.ts (see PLAN.md)
# 4. Deploy schema
bunx instant-cli push

# Development
bun run dev              # Start dev server (:3000)

# Deploy
git push                 # Auto-deploys to Cloudflare Pages
```

## Critical Files

### Must Read First
- **PLAN.md** - Complete implementation plan (8 phases, full schema, all mechanics)
- **instant-rules.md** - InstantDB best practices (READ before coding InstantDB features)

### Project Structure
```
VoteWar/
├── PLAN.md                  # Comprehensive implementation guide
├── CLAUDE.md                # This file
├── instant-rules.md         # InstantDB patterns (CRITICAL)
├── instant.schema.ts        # Database schema
├── app/                     # Next.js pages
│   ├── page.tsx            # Main dashboard
│   ├── market/             # Trading interface
│   ├── proposals/          # Voting interface
│   ├── actions/            # Turn-based actions
│   ├── rules/              # Rules browser
│   └── history/            # Game archives
├── components/
│   ├── market/             # Buy/sell, portfolio
│   ├── voting/             # Proposals, votes
│   ├── actions/            # Turn spending
│   └── ui/                 # Shared components
└── lib/
    ├── instant.ts          # InstantDB client
    ├── rules-engine.ts     # Apply/validate rules
    ├── pricing.ts          # Share prices
    ├── voting.ts           # Vote weights
    └── transactions.ts     # Transaction processing
```

## Tech Stack Rationale

### React 18 (not React 19)
**Why**: Proven Cloudflare Pages compatibility. React 19 has had deployment issues with Cloudflare adapters.

**References**:
- `the-body-electric` uses React 18 successfully on Cloudflare
- Safe, stable, well-tested

### Next.js 15 (not Next.js 16)
**Why**: Latest stable version that works reliably with Cloudflare Pages.

### InstantDB
**Why**:
- Real-time collaboration out of the box
- Optimistic updates for instant UI feedback (critical for game feel)
- No backend code needed
- Free tier sufficient for MVP (100 concurrent users, 2GB storage)
- Perfect for multiplayer games

### Bun
**Why**:
- Fast package manager and dev server
- Better performance than npm/pnpm
- Modern, maintained, ecosystem standard

### Cloudflare Pages
**Why**:
- Free unlimited bandwidth
- Auto-deploy from git
- Fast global CDN
- Proven in Quarterly Systems ecosystem

## InstantDB Schema Overview

See `PLAN.md` for complete schema definition. Core entities:

- **players** - Name, balance, turns, joinedAt
- **shares** - Name, price, supply, votingWeight
- **holdings** - Player-share ownership (quantity, avgPrice)
- **proposals** - Title, description, votes, status, expiresAt
- **votes** - Decision (for/against), weight, castAt
- **rules** - Key-value store (category, value, version)
- **transactions** - Immutable ledger (type, amount, timestamp)
- **activities** - Audit log (type, description, actor)
- **gameState** - Singleton (status, winCondition, winner)

**Relationships**: player→holdings→shares, proposals→votes, player→votes

## Development Workflow

### Phase-by-Phase Implementation

See `PLAN.md` for detailed breakdown. Summary:

1. **Phase 1**: Project setup, schema design, InstantDB config
2. **Phase 2**: Market & trading (buy/sell shares, portfolio)
3. **Phase 3**: Voting system (create proposals, cast votes)
4. **Phase 4**: Turn-based actions (earn money, whip votes)
5. **Phase 5**: Dynamic rules engine (vote on anything)
6. **Phase 6**: Meta-game (vote to end, win conditions)
7. **Phase 7**: Polish & integration (animations, branding)
8. **Phase 8**: Testing & deployment (Cloudflare Pages)

### MVP Scope (Start Here)
1. Basic trading (3 share types)
2. Economic voting only (fees, earn amounts)
3. Earn money action
4. Simple win condition (richest player)
5. Manual game reset

### Skip Until Later
- Authentication (start with team-wide state)
- Whip votes action
- Governance/mechanic voting
- Vote selling
- Complex pricing algorithms

## Coding Standards

### TypeScript
- Strict mode enabled
- No `any` types - use proper types from InstantDB
- Use status constants (no magic strings)

### React
- Server components by default
- "use client" only when needed (hooks, interactivity)
- Always handle `isLoading` and `error` states in queries

### InstantDB Patterns
**CRITICAL**: Read `instant-rules.md` before coding

```tsx
// Always handle loading/error
const { data, isLoading, error } = db.useQuery({
  players: {
    holdings: {
      share: {},
    },
  },
});

if (isLoading) return <LoadingSpinner />;
if (error) return <ErrorMessage error={error} />;
if (!data?.players) return <EmptyState />;

// Always use transactions for related changes
db.transact([
  db.tx.transactions[db.id()].update({
    type: "buy",
    amount: -cost,
    timestamp: Date.now(),
  }),
  db.tx.holdings[holdingId].update({
    quantity: newQuantity,
  }),
  db.tx.players[playerId].update({
    balance: newBalance,
  }),
]);

// Always use db.id() for new entities (never manual UUIDs)
const txId = db.id();
```

### Styling
- Tailwind CSS 4 utility classes
- Purple/blue gradient theme (match quarterly.systems)
- Responsive by default (mobile-first)
- Framer Motion for key animations (trades, votes, rule changes)

### File Naming
- Components: PascalCase (`TradeForm.tsx`)
- Utilities: camelCase (`calculatePrice.ts`)
- Pages: lowercase (`app/market/page.tsx`)

## Common Tasks

### Adding a New Rule Type
1. Define rule in `lib/rules-engine.ts` with default value
2. Add validation logic (min/max, type checking)
3. Create proposal form in `components/voting/ProposalForms/`
4. Apply rule in relevant game logic
5. Test rule change via voting

### Adding a New Share Type
1. Add to initial seed data or create via admin
2. Set name, price, supply, votingWeight
3. Verify market displays correctly
4. Test buy/sell transactions
5. Verify voting power calculations

### Creating a New Proposal Type
1. Define category (economic/governance/mechanic/meta)
2. Create form in `components/voting/ProposalForms/`
3. Define proposalData JSON structure
4. Add execution logic in `lib/rules-engine.ts`
5. Test full lifecycle (create→vote→execute)

### Updating Schema
```bash
# 1. Edit instant.schema.ts
# 2. Push to InstantDB
bunx instant-cli push
# 3. Restart dev server
bun run dev
```

## Game Balance Considerations

### Starting Values (TBD - adjust during testing)
- Player balance: $1000-$10000?
- Player turns: 3-5?
- Turn regeneration: 1/hour? 1/day?
- Proposal cost: $100-$500?
- Earn money amount: $50-$100/turn?
- Initial share prices: $10/$50/$100?

### Rule Constraints
Start conservative, can be voted looser:
- Trading fees: 0-10% (prevent 100% fees)
- Earn amounts: $10-$1000 (prevent inflation)
- Proposal costs: $1-$10000 (prevent spam)
- Vote duration: 1-168 hours (1 week max)
- Quorum: 10-100% (prevent deadlock)

### Balance Levers
If game becomes unbalanced:
- Adjust starting conditions via votes
- Change rule constraints via governance votes
- Add new share types via mechanic votes
- Change win conditions via meta votes

**Philosophy**: Let players self-balance through voting, minimal admin intervention.

## Testing Strategy

### Manual Testing
- [ ] Open 2-3 browsers simultaneously
- [ ] Buy shares in one, see price update in others
- [ ] Create proposal in one, vote in others
- [ ] Verify optimistic updates feel instant
- [ ] Test offline (disconnect network)
- [ ] Test slow network (DevTools throttling)

### Balance Testing
- [ ] Play multiple rounds
- [ ] Try different strategies (pure trading, pure voting, hybrid)
- [ ] Look for dominant strategies
- [ ] Test extreme rule changes
- [ ] Verify no softlocks (always a move available)

### Edge Cases
- [ ] Zero balance (can still vote if have shares)
- [ ] Zero turns (can still trade)
- [ ] Negative balances (prevent or allow?)
- [ ] Expired proposals (auto-close)
- [ ] Invalid proposal data (validation)

## Deployment

### Environment Variables
```bash
# .env.local
NEXT_PUBLIC_INSTANT_APP_ID=your_app_id_here
```

### Cloudflare Pages Configuration
- **Build command**: `bun run build`
- **Output directory**: `.next`
- **Node version**: 18+
- **Environment variables**: Add `NEXT_PUBLIC_INSTANT_APP_ID`

### Deploy
```bash
git add .
git commit -m "Your message"
git push                 # Auto-deploys to Cloudflare Pages
```

### Domain
Setup `votewar.quarterly.systems` subdomain in Cloudflare DNS

## Integration with Quarterly Systems

### Update Landing Page
`/Users/kmikeym/Projects/quarterly-systems-landing/src/pages/apps.astro`

Add VoteWar card:
```html
<div class="product-card">
  <h3>VoteWar</h3>
  <p>Governance experiment where everything is fungible</p>
  <span class="badge">Beta</span>
  <a href="https://votewar.quarterly.systems">Play VoteWar</a>
</div>
```

### Update Knowledge Base
`/Users/kmikeym/Projects/QuarterlyKB/content/index.md`

Add to products:
```markdown
8. **VoteWar** (Beta) - Experimental governance game
```

### Update Main CLAUDE.md
`/Users/kmikeym/Projects/CLAUDE.md`

Add to Core Applications section (see PLAN.md for exact text)

### Branding
- Purple/blue gradients (match quarterly.systems)
- "VoteWar - a Quarterly Systems product"
- "a K5M company" footer
- Navigation links to ecosystem

## Important Notes

- **ALWAYS use Bun** - Not npm, yarn, or pnpm (incompatible with some deps)
- **ALWAYS read instant-rules.md** - Before writing InstantDB code (prevents bugs)
- **ALWAYS handle loading states** - Never assume data is loaded (causes crashes)
- **ALWAYS use db.id()** - For new entities, never manual UUIDs (breaks InstantDB)
- **ALWAYS use transactions** - For related changes (prevents inconsistent state)
- **ALWAYS validate proposals** - Before execution (prevents game-breaking rules)
- **React 18 for Cloudflare** - Proven compatibility, don't upgrade to React 19 yet
- **Optimistic updates** - Critical for game feel, must be instant
- **Immutable ledgers** - Transactions and activities never deleted (audit trail)

## Game Theory & Strategy

### Expected Player Types
- **Traders**: Focus on market, maximize money
- **Politicians**: Focus on voting, control rules
- **Hybrids**: Balance trading and voting
- **Chaos Agents**: Vote for extreme rules
- **Stabilizers**: Vote to maintain balance

### Emergent Strategies to Watch For
- **Rule arbitrage**: Vote for rules that benefit your position
- **Vote buying**: Accumulate shares before important votes
- **Economic purist**: Ignore voting, pure trading
- **Political purist**: Ignore trading, pure influence
- **Coalition building**: Coordinate votes with others

### Balance Philosophy
- Start with constraints (prevent game-breaking)
- Let players vote to loosen constraints
- Trust the collective to self-balance
- Admin intervention only for truly broken states
- Document interesting emergent gameplay

## Resources

### Documentation
- **PLAN.md** - Complete implementation plan (READ FIRST)
- **instant-rules.md** - InstantDB patterns (READ before coding)
- **InstantDB Docs**: https://instantdb.com/docs
- **Next.js 15**: https://nextjs.org/docs
- **Tailwind CSS 4**: https://tailwindcss.com/docs
- **Framer Motion**: https://www.framer.com/motion/
- **Recharts**: https://recharts.org/

### Reference Projects
- **okr-dashboard**: Latest Next.js + InstantDB patterns
- **the-body-electric**: React 18 + Cloudflare deployment
- **News Dashboard**: Team-wide state without auth
- **InstantDemo**: Basic InstantDB usage examples

## Troubleshooting

### "Could not find InstantDB app"
- Check `.env.local` has `NEXT_PUBLIC_INSTANT_APP_ID`
- Verify app exists at https://instantdb.com/dash
- Restart dev server after env changes

### Schema changes not reflecting
- Run `bunx instant-cli push`
- Clear browser localStorage
- Hard refresh (Cmd+Shift+R)

### Optimistic updates not working
- Check you're using `db.transact()` correctly
- Verify transaction includes all related changes
- Check browser console for errors

### Voting power incorrect
- Verify share votingWeight in schema
- Check holdings calculation logic
- Ensure real-time updates to holdings

### Rules not applying
- Check `lib/rules-engine.ts` loads rules correctly
- Verify rule key matches proposal
- Check rule validation allows value
- Look for typos in rule keys

### Cloudflare deployment fails
- Verify React 18 + Next.js 15 versions
- Check build succeeds locally (`bun run build`)
- Review Cloudflare build logs
- Verify environment variables set

## Commands Reference

```bash
# Development
bun run dev              # Start dev server (:3000)
bun run build            # Production build
bun run start            # Run production build locally

# InstantDB
bunx instant-cli login   # One-time authentication
bunx instant-cli push    # Push schema changes
bunx instant-cli pull    # Pull remote schema

# Dependencies
bun add package-name     # Add dependency
bun add -D dev-package   # Add dev dependency
bun install              # Install all dependencies

# Git & Deploy
git add .
git commit -m "message"
git push                 # Triggers Cloudflare auto-deploy

# Type checking
bun run type-check       # Check TypeScript

# Linting
bun run lint             # Run ESLint
```

## Contact & Ecosystem

Part of **Quarterly Systems** - https://quarterly.systems

**Products**:
1. VibeCode Platform
2. Office Communications
3. Operational Status
4. Knowledge Base
5. Vibe News
6. Branch
7. OKR Game Board
8. **VoteWar** (this project)

"a K5M company"

## Next Steps

1. Read `PLAN.md` completely (understand full vision)
2. Read `instant-rules.md` (critical InstantDB patterns)
3. Setup Next.js 15 + InstantDB (follow Quick Start)
4. Implement Phase 1 (schema + basic structure)
5. Build MVP features (market, economic voting, earn action)
6. Test multiplayer (2-3 browsers)
7. Deploy to Cloudflare Pages
8. Play and iterate on balance
9. Add advanced features (governance/mechanic voting, meta-game)
10. Integrate with Quarterly Systems ecosystem

VoteWar is an ambitious exploration of fungibility, governance, and emergent gameplay. Have fun building it!
