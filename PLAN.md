# VoteWar Implementation Plan

## Game Vision

VoteWar is a radical experiment in governance and economics where **everything is fungible**. Players can exchange time for money, money for votes, votes for rule changes, and shares for voting power. The game explores what happens when all resources—including the rules of the game itself—become tradeable commodities.

### Core Concept
- **Time ↔ Money**: Spend turns to earn cash
- **Money ↔ Votes**: Sell voting power for immediate cash
- **Shares ↔ Voting Power**: Share ownership determines political influence
- **Votes ↔ Rules**: Vote to change any aspect of the game (economic, governance, mechanics)
- **Meta-Governance**: Players can vote on win conditions and when/how the game ends

## Tech Stack (Cloudflare-Compatible)

- **Framework**: Next.js 15 (App Router)
- **Runtime**: Bun (package manager + dev server)
- **React**: React 18 (proven Cloudflare compatibility)
- **Database**: InstantDB (@instantdb/react)
- **Styling**: Tailwind CSS 4
- **Animations**: Framer Motion
- **Charts**: Recharts (price graphs, vote tallies)
- **Icons**: Lucide React
- **TypeScript**: TypeScript 5
- **Deployment**: Cloudflare Pages
- **Domain**: votewar.quarterly.systems
- **Cost**: $0/month (Cloudflare + InstantDB free tiers)

### Why This Stack?
- **React 18 + Next.js 15**: Proven to work on Cloudflare (same as the-body-electric)
- **InstantDB**: Real-time collaboration, optimistic updates, perfect for multiplayer games
- **Bun**: Fast package manager and dev server
- **Cloudflare Pages**: Free, fast, auto-deploy from git

## Game Mechanics

### 1. Share-Based Voting Power (Stakeholder Model)
- Players buy and sell shares in a market
- Different share types have different voting weights
- Your holdings determine your influence in votes
- Creates "corporate governance" dynamics

### 2. Turn-Based Actions
Players choose how to spend turns:
- **Trade Shares**: Buy/sell (instant, no turn cost)
- **Earn Money**: Spend turn to get cash injection
- **Whip Votes**: Spend turn to campaign/influence others
- **Create Proposal**: Spend turn + cash to submit vote

### 3. Voting on Everything
Players can propose votes to change:
- **Economic Rules**: Trading fees, earn amounts, share prices, taxes
- **Governance Rules**: Vote thresholds, proposal costs, quorum requirements
- **Mechanics**: New share types, special abilities, turn costs, game features
- **Win Conditions**: How winner is determined, when game ends

### 4. Fungible Resources
Everything can be exchanged:
- Sell your votes for immediate cash
- Spend money to create proposals
- Convert turns into money
- Trade shares to gain political power

### 5. Player-Voted Win Conditions
- No fixed end state
- Players vote on how/when game ends
- Can vote on win condition criteria (richest, most shares, most votes, etc.)
- Meta: the game's rules about winning are themselves votable

## InstantDB Schema Design

### Core Entities

```typescript
const graph = i.graph({
  // Players
  players: i.entity({
    name: i.string(),
    balance: i.number(),          // Current money/points
    turns: i.number(),            // Available turns
    joinedAt: i.number(),
    isActive: i.boolean(),
    color: i.string().optional(), // Player color for UI
  }),

  // Share Types
  shares: i.entity({
    name: i.string(),
    symbol: i.string(),           // e.g., "DEMO", "GOV", "TECH"
    description: i.string(),
    currentPrice: i.number(),
    totalSupply: i.number(),
    votingWeight: i.number(),     // Weight per share in votes
    category: i.string(),         // 'blue-chip' | 'growth' | 'speculative'
    createdAt: i.number(),
  }),

  // Player Share Holdings
  holdings: i.entity({
    quantity: i.number(),
    averagePrice: i.number(),     // For profit/loss calculation
    acquiredAt: i.number(),
  }),

  // Proposals (for voting)
  proposals: i.entity({
    title: i.string(),
    description: i.string(),
    category: i.string(),         // 'economic' | 'governance' | 'mechanic' | 'meta'
    proposedBy: i.string(),       // Player name
    status: i.string(),           // 'active' | 'passed' | 'rejected' | 'expired'
    votesFor: i.number(),
    votesAgainst: i.number(),
    totalWeight: i.number(),      // Total voting power cast
    quorumRequired: i.number(),   // Minimum participation needed
    thresholdRequired: i.number(), // % needed to pass (e.g., 0.5 = 50%)
    createdAt: i.number(),
    expiresAt: i.number(),
    proposalData: i.json(),       // Specific rule changes (flexible)
    executedAt: i.number().optional(),
  }),

  // Individual Votes
  votes: i.entity({
    decision: i.string(),         // 'for' | 'against' | 'abstain'
    weight: i.number(),           // Calculated from share holdings
    comment: i.string().optional(),
    castAt: i.number(),
  }),

  // Game Rules (Dynamic)
  rules: i.entity({
    key: i.string(),              // Unique rule identifier
    value: i.json(),              // Rule value (flexible type)
    category: i.string(),         // 'economic' | 'governance' | 'mechanic'
    description: i.string(),
    updatedAt: i.number(),
    updatedBy: i.string(),        // Player name
    version: i.number(),          // Track rule changes over time
  }),

  // Transactions (Immutable Ledger)
  transactions: i.entity({
    playerId: i.string(),         // Player who initiated
    type: i.string(),             // 'buy' | 'sell' | 'earn' | 'whip' | 'proposal_cost'
    shareSymbol: i.string().optional(), // For buy/sell
    quantity: i.number().optional(),
    price: i.number().optional(),
    amount: i.number(),           // Money change
    balanceAfter: i.number(),     // Balance after transaction
    timestamp: i.number(),
    metadata: i.json().optional(), // Additional context
  }),

  // Activity Feed (Audit Log)
  activities: i.entity({
    type: i.string(),             // 'trade' | 'vote' | 'proposal' | 'rule_change' | 'turn_action'
    description: i.string(),
    actor: i.string(),            // Player name
    timestamp: i.number(),
    metadata: i.json().optional(),
    icon: i.string().optional(),  // For UI display
  }),

  // Game State (Singleton)
  gameState: i.entity({
    currentRound: i.number(),
    gameStatus: i.string(),       // 'active' | 'ended' | 'voting_to_end'
    winCondition: i.json().optional(), // Current win condition
    startedAt: i.number(),
    endedAt: i.number().optional(),
    winner: i.string().optional(),
  }),
}, {
  // Relationships
  playerHoldings: {
    forward: { on: "players", has: "many", label: "holdings" },
    reverse: { on: "holdings", has: "one", label: "player" },
  },
  shareHoldings: {
    forward: { on: "shares", has: "many", label: "holdings" },
    reverse: { on: "holdings", has: "one", label: "share" },
  },
  proposalVotes: {
    forward: { on: "proposals", has: "many", label: "votes" },
    reverse: { on: "votes", has: "one", label: "proposal" },
  },
  playerVotes: {
    forward: { on: "players", has: "many", label: "votes" },
    reverse: { on: "votes", has: "one", label: "player" },
  },
  playerTransactions: {
    forward: { on: "players", has: "many", label: "transactions" },
    reverse: { on: "transactions", has: "one", label: "player" },
  },
  playerProposals: {
    forward: { on: "players", has: "many", label: "proposals" },
    reverse: { on: "proposals", has: "one", label: "proposer" },
  },
});
```

### Key Schema Principles
- **Immutable Ledgers**: transactions and activities never deleted
- **Indexed Fields**: Index anything you filter/order by (see instant-rules.md)
- **JSON Flexibility**: Use JSON for variable rule data, proposal details
- **Relationships**: Proper foreign keys for queries
- **Timestamps**: Unix timestamps for all time-based data

## Implementation Phases

### Phase 1: Project Setup & Schema
**Goal**: Get project scaffolded with InstantDB configured

1. Create Next.js 15 project with Bun
   ```bash
   cd /Users/kmikeym/Projects/VoteWar
   bun create next-app . --typescript --tailwind --app --bun
   ```

2. Install dependencies
   ```bash
   bun add @instantdb/react framer-motion lucide-react recharts
   bun add -D @types/node
   ```

3. Setup InstantDB
   - Create app at https://instantdb.com/dash
   - Copy app ID to `.env.local`
   - Create `instant.schema.ts` with full schema above
   - Create `lib/instant.ts` with client setup

4. Copy critical files
   - Copy `instant-rules.md` from okr-dashboard (MUST READ before coding)
   - Study InstantDB patterns

5. Push schema to InstantDB
   ```bash
   bunx instant-cli push
   ```

6. Create base layout with Quarterly Systems branding
   - Purple/blue theme
   - "a K5M company" footer
   - Navigation links to ecosystem

**Deliverables**:
- Working Next.js 15 app
- InstantDB schema deployed
- Base layout with branding

### Phase 2: Market & Trading System
**Goal**: Players can buy/sell shares and see their holdings

1. **Market Interface** (`app/market/page.tsx`)
   - Display all share types with current prices
   - Real-time price updates via InstantDB
   - Price charts using Recharts
   - Supply/demand indicators

2. **Buy/Sell Components** (`components/market/TradeForm.tsx`)
   - Select share type
   - Enter quantity
   - Show total cost
   - Confirm transaction
   - Optimistic UI updates (InstantDB pattern)

3. **Holdings Dashboard** (`components/market/Portfolio.tsx`)
   - List player's shares
   - Show current value vs. purchase price (P&L)
   - Total portfolio value
   - Voting power calculation

4. **Price Calculation Logic** (`lib/pricing.ts`)
   - Dynamic pricing based on supply/demand
   - Initial price discovery
   - Price history tracking
   - Market cap calculations

5. **Transaction Processing** (`lib/transactions.ts`)
   - Validate balance before buy
   - Update holdings (create or increment)
   - Create immutable transaction record
   - Update player balance
   - Use InstantDB transactions for atomicity

6. **Balance Display**
   - Prominent money display
   - Transaction history
   - Earnings/spending breakdown

**Deliverables**:
- Working market with buy/sell
- Real-time price updates
- Holdings tracking
- Transaction ledger

### Phase 3: Voting System
**Goal**: Players can create proposals and vote based on share ownership

1. **Proposal Creation Form** (`components/voting/CreateProposal.tsx`)
   - Title and description
   - Category selection (economic/governance/mechanic/meta)
   - Rule change specification (varies by category)
   - Cost calculation (spend money + turn)
   - Submission with validation

2. **Proposal List** (`app/proposals/page.tsx`)
   - Active proposals
   - Filter by category
   - Sort by votes, time remaining
   - Real-time vote counts
   - Expired proposals in separate section

3. **Voting Interface** (`components/voting/VoteCard.tsx`)
   - Proposal details
   - For/Against/Abstain buttons
   - Show your voting power (calculated from holdings)
   - Real-time vote tallies
   - Progress bars for quorum/threshold
   - Time remaining countdown

4. **Vote Weight Calculation** (`lib/voting.ts`)
   - Query player's holdings
   - Calculate total voting power (shares × votingWeight)
   - Cache calculations for performance
   - Update when holdings change

5. **Vote Tallying** (`lib/voting.ts`)
   - Sum votes for/against
   - Calculate total weight cast
   - Check quorum requirement
   - Check threshold percentage
   - Auto-close when expired

6. **Proposal Execution** (`lib/rules-engine.ts`)
   - Detect passed proposals
   - Parse proposalData JSON
   - Apply rule changes to rules table
   - Create activity log entry
   - Update proposal status to 'executed'

7. **Vote History**
   - Show past votes by player
   - Show proposal outcomes
   - Historical vote weights

**Deliverables**:
- Proposal creation with costs
- Real-time voting interface
- Share-based voting power
- Automatic proposal execution

### Phase 4: Turn-Based Action System
**Goal**: Players manage turns and choose between different actions

1. **Turn Tracking** (`lib/turns.ts`)
   - Turns per player (stored in players table)
   - Turn regeneration logic (time-based or rule-based)
   - Turn spending validation
   - Turn history

2. **Action Types** (`components/actions/`)
   - **EarnMoney**: Spend turn → get cash (amount from rules)
   - **WhipVotes**: Spend turn → bonus campaign effects (TBD in later phase)
   - **CreateProposal**: Spend turn + cash → submit proposal
   - **Trade**: No turn cost (instant)

3. **Action Interface** (`app/actions/page.tsx`)
   - Available turns display
   - Action buttons with costs
   - Confirmation dialogs
   - Action history feed

4. **Action Processing**
   - Validate turn availability
   - Deduct turns
   - Execute action effect
   - Create transaction record
   - Create activity log

5. **Turn Regeneration**
   - Rule-based regeneration rate
   - Can be changed via votes
   - Background check or manual refresh

**Deliverables**:
- Turn tracking system
- Earn money action
- Proposal creation costs turns
- Action history

### Phase 5: Dynamic Rules Engine
**Goal**: Votes can change any rule; game adapts to new rules

1. **Rule Categories Implementation**

   **Economic Rules**:
   - `trading_fee_percent`: Fee on trades (0-10%)
   - `earn_money_amount`: Cash from earn action
   - `proposal_cost`: Money to create proposal
   - `share_price_[symbol]`: Override share prices
   - `dividend_rate_[symbol]`: Passive income from shares

   **Governance Rules**:
   - `vote_quorum_percent`: Min participation (0-100%)
   - `vote_threshold_percent`: % needed to pass (50-100%)
   - `vote_duration_hours`: How long proposals stay open
   - `proposal_turn_cost`: Turns to create proposal
   - `whip_vote_cost`: Turns to whip votes

   **Mechanic Rules**:
   - `turn_regeneration_rate`: Turns per hour/day
   - `starting_balance`: Money for new players
   - `starting_turns`: Turns for new players
   - `max_turns`: Turn cap
   - `enable_vote_selling`: Allow selling votes for cash
   - `enable_share_creation`: Players can create new shares

   **Meta Rules**:
   - `win_condition_type`: 'richest' | 'most_shares' | 'most_votes' | 'custom'
   - `game_end_threshold`: Trigger for checking win
   - `allow_game_end_vote`: Can vote to end game

2. **Rule Storage** (`lib/rules-engine.ts`)
   - Load rules from InstantDB rules table
   - Cache in memory for performance
   - Invalidate cache on rule changes
   - Default values for missing rules

3. **Rule Application**
   - Check rule before each action
   - Apply fees, costs, limits based on current rules
   - Real-time rule updates across all clients

4. **Proposal Types by Category** (`components/voting/ProposalForms/`)
   - `EconomicProposal.tsx`: Select rule, enter new value
   - `GovernanceProposal.tsx`: Vote parameter changes
   - `MechanicProposal.tsx`: Feature toggles, new mechanics
   - `MetaProposal.tsx`: Win conditions, game end

5. **Rule Validation** (`lib/rules-engine.ts`)
   - Prevent game-breaking values (e.g., negative costs)
   - Configurable limits per rule
   - Can be changed via governance votes

6. **Rule History** (`app/rules/page.tsx`)
   - Current rules display
   - Rule change history
   - Who changed what when
   - Version tracking

**Deliverables**:
- Complete rules system
- Different proposal types for each category
- Rule application throughout app
- Rule history and versioning

### Phase 6: Meta-Game & Win Conditions
**Goal**: Players can vote on how to win and when to end the game

1. **Win Condition Types**
   - **Richest Player**: Highest balance
   - **Most Shares**: Largest portfolio
   - **Most Voting Power**: Greatest influence
   - **Combo Score**: Weighted formula
   - **Custom Condition**: JSON-defined logic

2. **Vote to End Game** (`components/meta/EndGameProposal.tsx`)
   - Special proposal type
   - Requires high quorum (e.g., 75%)
   - Specifies win condition to use
   - Triggers game end if passed

3. **Win Condition Voting** (`components/meta/WinConditionProposal.tsx`)
   - Propose new win condition
   - Define scoring formula
   - Change active win condition
   - Doesn't end game, just changes criteria

4. **Leaderboard** (`components/meta/Leaderboard.tsx`)
   - Real-time rankings
   - Score based on current win condition
   - Multiple views (money, shares, power)
   - Historical rankings

5. **Game End Flow**
   - Detect when end-game vote passes
   - Calculate winner using active win condition
   - Display winner announcement
   - Archive game state
   - Option to start new round

6. **Game Archives** (`app/history/page.tsx`)
   - Past game records
   - Winners and final scores
   - Rule states at game end
   - Notable events

**Deliverables**:
- Votable win conditions
- Vote-to-end-game mechanism
- Dynamic leaderboards
- Game archive system

### Phase 7: Polish & Integration
**Goal**: Smooth UX, real-time feel, ecosystem integration

1. **Real-Time Updates**
   - InstantDB subscriptions everywhere
   - Optimistic UI updates
   - Loading states
   - Error handling

2. **Animations** (Framer Motion)
   - Trade confirmations (coins flying)
   - Vote casting (ballot animation)
   - Proposal passing (celebration)
   - Rule changes (notification banner)
   - Price changes (number transitions)

3. **Notifications** (`components/ui/Notifications.tsx`)
   - Toast messages for important events
   - Your proposal passed/rejected
   - Someone whipped your vote
   - Rule changes affecting you
   - Game end announcements

4. **Activity Feed** (`components/ActivityFeed.tsx`)
   - Live stream of all game events
   - Filterable by type
   - Player-specific view
   - Real-time updates

5. **Help & Tutorial** (`components/help/`)
   - "How to Play" modal
   - Explain fungibility concept
   - Show example strategies
   - Rule reference guide
   - Keyboard shortcuts

6. **Quarterly Systems Branding**
   - Purple/blue gradient theme
   - "VoteWar - a Quarterly Systems product"
   - "a K5M company" footer
   - Links to other products
   - Consistent typography

7. **Responsive Design**
   - Mobile-friendly layouts
   - Touch-friendly buttons
   - Responsive charts
   - Adaptive navigation

8. **Performance Optimization**
   - Proper InstantDB indexing
   - Query optimization
   - Lazy loading
   - Code splitting

**Deliverables**:
- Polished animations and transitions
- Comprehensive help system
- Full ecosystem integration
- Responsive across devices

### Phase 8: Testing & Deployment
**Goal**: Ship to votewar.quarterly.systems

1. **Multi-Player Testing**
   - Open 3+ browser tabs
   - Test all real-time features
   - Verify optimistic updates
   - Check conflict resolution
   - Test simultaneous actions

2. **Balance Testing**
   - Play multiple rounds
   - Look for degenerate strategies
   - Adjust starting values
   - Test edge cases (no money, no turns, etc.)

3. **Rule Testing**
   - Vote to change each rule type
   - Verify rules apply correctly
   - Test extreme values
   - Check validation limits

4. **Edge Cases**
   - Negative balances
   - Division by zero in calculations
   - Expired proposals
   - Invalid proposal data
   - Network disconnections

5. **Performance Testing**
   - Load with 100+ proposals
   - Many simultaneous votes
   - Large transaction history
   - Check query performance
   - Verify indexes working

6. **Cloudflare Pages Setup**
   - Create new project in Cloudflare
   - Connect to GitHub repo
   - Configure build settings:
     - Build command: `bun run build`
     - Output directory: `.next`
     - Node version: 18+
   - Add environment variables:
     - `NEXT_PUBLIC_INSTANT_APP_ID`

7. **Domain Configuration**
   - Add `votewar.quarterly.systems` subdomain
   - Configure DNS in Cloudflare
   - Enable HTTPS
   - Test deployment

8. **Monitoring Setup**
   - InstantDB dashboard
   - Error tracking
   - Usage analytics
   - Performance monitoring

9. **Update Quarterly Systems Ecosystem**
   - Add to `quarterly-systems-landing/src/pages/apps.astro`
   - Add to `QuarterlyKB/content/index.md`
   - Update main `CLAUDE.md` in Projects folder
   - Add VoteWar to product list (#8)

**Deliverables**:
- Fully tested application
- Deployed to votewar.quarterly.systems
- Listed in Quarterly Systems ecosystem
- Monitoring in place

## File Structure

```
VoteWar/
├── app/                          # Next.js 15 App Router
│   ├── layout.tsx               # Root layout with branding
│   ├── page.tsx                 # Dashboard/home
│   ├── market/
│   │   └── page.tsx             # Trading interface
│   ├── proposals/
│   │   ├── page.tsx             # All proposals
│   │   ├── create/
│   │   │   └── page.tsx         # Create proposal
│   │   └── [id]/
│   │       └── page.tsx         # Proposal detail
│   ├── actions/
│   │   └── page.tsx             # Turn-based actions
│   ├── rules/
│   │   └── page.tsx             # Rules browser
│   ├── players/
│   │   └── page.tsx             # Leaderboard
│   └── history/
│       └── page.tsx             # Game archives
│
├── components/
│   ├── market/
│   │   ├── TradeForm.tsx        # Buy/sell interface
│   │   ├── Portfolio.tsx        # Holdings display
│   │   ├── PriceChart.tsx       # Price history chart
│   │   └── MarketOverview.tsx   # All shares summary
│   ├── voting/
│   │   ├── CreateProposal.tsx   # Proposal form
│   │   ├── VoteCard.tsx         # Proposal + voting UI
│   │   ├── VoteButton.tsx       # For/Against/Abstain
│   │   ├── ProposalList.tsx     # All proposals
│   │   └── ProposalForms/
│   │       ├── EconomicProposal.tsx
│   │       ├── GovernanceProposal.tsx
│   │       ├── MechanicProposal.tsx
│   │       └── MetaProposal.tsx
│   ├── actions/
│   │   ├── ActionButton.tsx     # Generic action button
│   │   ├── EarnMoneyAction.tsx
│   │   ├── WhipVoteAction.tsx
│   │   └── TurnDisplay.tsx      # Available turns
│   ├── rules/
│   │   ├── RuleCard.tsx         # Display single rule
│   │   ├── RulesList.tsx        # All current rules
│   │   └── RuleHistory.tsx      # Change history
│   ├── meta/
│   │   ├── Leaderboard.tsx      # Rankings
│   │   ├── EndGameProposal.tsx  # Vote to end
│   │   └── WinConditionProposal.tsx
│   ├── help/
│   │   ├── HowToPlay.tsx        # Tutorial modal
│   │   └── RuleReference.tsx    # Quick reference
│   ├── ui/
│   │   ├── Button.tsx           # Base button
│   │   ├── Card.tsx             # Base card
│   │   ├── Modal.tsx            # Modal dialog
│   │   ├── Notifications.tsx    # Toast system
│   │   └── Header.tsx           # App header
│   ├── ActivityFeed.tsx         # Live activity stream
│   └── Footer.tsx               # "a K5M company"
│
├── lib/
│   ├── instant.ts               # InstantDB client + constants
│   ├── rules-engine.ts          # Load/apply/validate rules
│   ├── pricing.ts               # Share price calculations
│   ├── voting.ts                # Vote weight calculations
│   ├── transactions.ts          # Transaction processing
│   ├── turns.ts                 # Turn management
│   └── utils.ts                 # General utilities
│
├── instant.schema.ts            # InstantDB schema definition
├── instant-rules.md             # InstantDB best practices (MUST READ)
├── PLAN.md                      # This file
├── CLAUDE.md                    # Project guidance for Claude Code
├── .env.local.example           # Environment template
├── .env.local                   # Actual env (not in git)
├── package.json                 # Dependencies
├── tailwind.config.ts           # Tailwind configuration
├── tsconfig.json                # TypeScript config
└── next.config.js               # Next.js config
```

## MVP Scope (Launch With This)

### Must-Have Features
1. **3 Share Types** (Blue-chip, Growth, Speculative)
2. **Basic Trading** (Buy/sell with real-time prices)
3. **Holdings Tracking** (Portfolio view with P&L)
4. **Economic Voting** (Change fees, earn amounts)
5. **Turn Spending** (Earn money action)
6. **Simple Win Condition** (Richest player)
7. **Manual Game Reset** (Admin can reset)

### Nice-to-Have (Post-MVP)
1. Whip votes action
2. Governance voting (change vote rules)
3. Mechanic voting (new features)
4. Vote to end game
5. Multiple win conditions
6. Vote selling for cash
7. Share dividends
8. Complex pricing algorithms
9. Vote delegation
10. Player coalitions

### Skip for Later
1. Authentication (start with team-wide state like News Dashboard)
2. Player profiles/avatars
3. Achievements/badges
4. Historical charts beyond basics
5. Mobile app
6. API for external integrations
7. AI opponents
8. Multi-game instances

## Key Design Principles

### 1. Everything is Fungible
The core innovation is that all game resources can be exchanged:
- Time (turns) → Money (earn action)
- Money → Proposals (proposal cost)
- Shares → Voting Power (holdings)
- Voting Power → Rules (proposals)
- Rules → Everything (rules affect all systems)

This creates interesting economic/political dynamics and explores questions about governance and incentive structures.

### 2. Share-Based Voting Power
Unlike one-person-one-vote, VoteWar uses a stakeholder model where your influence depends on your holdings. This:
- Creates incentive to accumulate shares
- Links economic and political systems
- Mimics corporate governance structures
- Rewards long-term investment

### 3. Maximum Player Agency
Players can vote on anything:
- Economic parameters (prices, fees, earnings)
- Governance rules (how voting works)
- Game mechanics (what features exist)
- Meta rules (win conditions, game end)

This makes the game highly dynamic and unpredictable, but also requires careful balance to prevent game-breaking states.

### 4. Optimistic UI + Real-Time
Using InstantDB's optimistic updates, all actions feel instant:
- Trades execute immediately
- Votes appear right away
- Prices update across all clients
- Proposals show live vote counts

This is critical for game feel—players must see immediate feedback.

### 5. Immutable Audit Trail
All transactions and activities are never deleted:
- Complete transaction history
- Full vote records
- Rule change history
- Activity feed

This provides transparency and allows for historical analysis and disputes resolution.

## Risk Mitigation

### Risk: Game-Breaking Rule Changes
**Mitigation**:
- Start with constrained rule ranges (e.g., fees 0-10%, not 0-100%)
- Validation on rule proposals (prevent negatives, infinity, etc.)
- High quorum for mechanic/meta votes (75%+)
- Can vote to revert recent rule changes
- Admin override for truly broken states
- Game reset option as last resort

### Risk: Runaway Leader
**Mitigation**:
- Progressive fees (tax the rich)
- Vote costs scale with wealth
- Coalition mechanics (ganging up on leader)
- Multiple win conditions (not just money)
- Time-limited rounds (reset prevents permanent dominance)

### Risk: Dead Game State
**Mitigation**:
- Automatic turn regeneration (everyone gets moves)
- Free starter money for bankrupt players
- Vote to change rules if stuck
- Vote to end game and restart
- Admin can inject resources

### Risk: Vote Stalemates
**Mitigation**:
- Proposal expiration (decisions get made)
- Quorum requirements (force participation)
- Abstain option (reduce gridlock)
- Vote weights prevent exact ties (unlikely)
- Can vote to change quorum rules

### Risk: Cloudflare Deployment Issues
**Mitigation**:
- Using React 18 + Next.js 15 (proven stack)
- Following the-body-electric patterns
- Test deployment early and often
- Fallback to Vercel if needed
- Document any Cloudflare-specific issues

## Success Metrics

### Engagement
- Players active daily
- All three systems used (trading, voting, actions)
- Proposals created regularly
- Votes have good participation (>50% quorum)

### Balance
- No single dominant strategy emerges
- Multiple viable paths to influence
- Rules change but game remains playable
- Different players win different rounds

### Emergent Gameplay
- Players discover unexpected strategies
- Coalitions form naturally
- Economic/political cycles emerge
- Meta-game develops (voting on how to vote)

### Technical
- Real-time updates work reliably
- Optimistic UI feels instant
- No data loss or corruption
- Scales to 10-20 concurrent players

## Future Enhancements

### Phase 9+: Advanced Features
1. **Vote Selling**: Direct fungibility of votes for cash
2. **Vote Delegation**: Proxy your voting power to others
3. **Coalitions**: Formal alliances with shared goals
4. **Share Dividends**: Passive income from holdings
5. **Advanced Pricing**: Orderbook, limit orders, market maker
6. **Dynamic Share Creation**: Players vote to create new share types
7. **Special Abilities**: Shares grant unique powers
8. **Time-Based Rules**: Scheduled rule changes
9. **Conditional Rules**: Rules that trigger on events
10. **Rule Proposals Templates**: Common proposal types
11. **Vote Outcomes Prediction Markets**: Bet on proposal outcomes
12. **Reputation System**: Track player voting history
13. **Achievements**: Badges for milestones
14. **Multi-Game Instances**: Separate game rooms
15. **Authentication**: Per-player identity via InstantDB magic codes

### Integration with Quarterly Systems
1. **Status API**: Show active games count
2. **Knowledge Base**: Strategy guides and rule reference
3. **News Dashboard**: VoteWar game news feed
4. **Branch**: Social graph of VoteWar players
5. **Cross-Product Auth**: Unified Quarterly Systems identity

## References

### Critical Reading
- `/Users/kmikeym/Projects/VoteWar/instant-rules.md` - **MUST READ before coding InstantDB**
- `/Users/kmikeym/Projects/okr-dashboard/CLAUDE.md` - Reference for Next.js + InstantDB patterns
- `/Users/kmikeym/Projects/the-body-electric/CLAUDE.md` - Cloudflare deployment patterns
- `/Users/kmikeym/Projects/News Dashboard/CLAUDE.md` - Team-wide state without auth

### Example Code to Study
- `/Users/kmikeym/Projects/okr-dashboard/instant.schema.ts` - Schema structure
- `/Users/kmikeym/Projects/okr-dashboard/lib/instant.ts` - Client setup
- `/Users/kmikeym/Projects/the-body-electric/src/` - React 18 + Vite patterns
- `/Users/kmikeym/Projects/InstantDemo/demotime/` - Basic InstantDB usage

### Documentation
- InstantDB: https://instantdb.com/docs
- Next.js 15: https://nextjs.org/docs
- Tailwind CSS 4: https://tailwindcss.com/docs
- Framer Motion: https://www.framer.com/motion/
- Recharts: https://recharts.org/

## Development Commands

```bash
# Initial setup
cd /Users/kmikeym/Projects/VoteWar
bun create next-app . --typescript --tailwind --app --bun
bun add @instantdb/react framer-motion lucide-react recharts

# Development
bun run dev              # Start dev server (http://localhost:3000)

# InstantDB
bunx instant-cli login   # One-time login
bunx instant-cli push    # Push schema changes
bunx instant-cli pull    # Pull remote schema

# Build & Deploy
bun run build            # Production build
bun run start            # Production server
git push                 # Triggers Cloudflare Pages deploy

# Type checking
bun run type-check       # TypeScript check

# Linting
bun run lint             # ESLint
```

## Environment Variables

```bash
# .env.local
NEXT_PUBLIC_INSTANT_APP_ID=your_app_id_here
```

## Quarterly Systems Integration

### Update Landing Page
File: `/Users/kmikeym/Projects/quarterly-systems-landing/src/pages/apps.astro`

Add VoteWar to products list:
```html
<div class="product-card">
  <h3>VoteWar</h3>
  <p>A radical experiment in governance where players vote on the rules of the game itself</p>
  <span class="badge">Beta</span>
  <a href="https://votewar.quarterly.systems">Launch VoteWar</a>
</div>
```

### Update Knowledge Base
File: `/Users/kmikeym/Projects/QuarterlyKB/content/index.md`

Add to products section:
```markdown
8. **VoteWar** (Beta) - Governance experiment where everything is fungible
```

### Update Main CLAUDE.md
File: `/Users/kmikeym/Projects/CLAUDE.md`

Add to Core Applications:
```markdown
**VoteWar/** - Governance and economics game
- **Tech**: Next.js 15, React 18, InstantDB, Bun, Tailwind CSS 4
- **Deploy**: Cloudflare Pages
- **Commands**: `bun run dev`, `bunx instant-cli push/pull`
- **URL**: https://votewar.quarterly.systems
- Experimental game about fungibility and governance
- Players trade shares, vote on rules, spend turns
- Everything is tradeable: time, money, votes, rules
- Real-time multiplayer with optimistic updates
- See individual CLAUDE.md for game mechanics
```

## Questions to Resolve During Development

1. **Starting balance**: $1000? $10000? Affects game pace
2. **Starting turns**: 3? 5? How often do they regenerate?
3. **Proposal costs**: $100? $500? 1 turn?
4. **Earn money amount**: $50/turn? $100/turn?
5. **Initial share prices**: $10, $50, $100 for blue/growth/spec?
6. **Vote duration**: 24 hours? 72 hours? 1 week?
7. **Quorum requirements**: 50%? 66%? Varies by proposal type?
8. **Threshold to pass**: Simple majority (50%+1)? Supermajority (66%)?
9. **Trading fees**: 0%? 1%? 5%?
10. **Max holdings per share**: Unlimited? Cap at 100?

These can all be adjusted through gameplay testing and potentially made votable themselves.

## Game Theory Considerations

### Interesting Dynamics to Watch For
- **Plutocracy vs. Democracy**: Does wealth concentrate power too much?
- **Short-term vs. Long-term**: Do traders or holders dominate?
- **Economic vs. Political**: Can you win with pure economics or pure politics?
- **Individual vs. Coalition**: Are coalitions necessary or can solo players win?
- **Chaos vs. Stability**: Do players vote for chaos or try to stabilize?

### Potential Emergent Strategies
- **Rule arbitrage**: Vote for rules that benefit your position
- **Vote buying**: Accumulate shares before important votes
- **Chaos agent**: Vote for extreme rules to create opportunities
- **Stabilizer**: Vote to maintain balanced rules
- **Economic purist**: Focus only on trading, ignore voting
- **Political purist**: Focus on voting influence, minimal trading
- **Hybrid optimizer**: Balance all systems for maximum advantage

### Balance Levers
If certain strategies dominate, can adjust:
- Starting conditions (balance, turns, shares)
- Rule ranges (min/max values)
- Action costs (turns, money)
- Vote requirements (quorum, threshold)
- Proposal types (enable/disable categories)
- Win conditions (change what matters)

All of these can be adjusted via votes, making the game self-balancing through player consensus.

---

## Next Steps

1. **Read this PLAN.md completely**
2. **Read instant-rules.md** (copy from okr-dashboard)
3. **Setup Next.js 15 project** with Bun
4. **Create InstantDB app** and configure
5. **Implement Phase 1** (schema and setup)
6. **Test real-time sync** with multiple browsers
7. **Iterate through Phases 2-8**
8. **Deploy to votewar.quarterly.systems**
9. **Integrate with Quarterly Systems ecosystem**
10. **Play and balance!**

VoteWar is an ambitious experiment in decentralized governance and fungible resources. The goal is to create emergent, dynamic gameplay that reveals insights about political and economic systems. Let's build it!
