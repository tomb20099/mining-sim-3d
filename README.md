# Mining Sim 3D 🏔️⛏️

A feature-rich 3D mobile mining simulator with leaderboards, referral system, and monetization through ads and in-app purchases.

## Features

- **3D Mining Gameplay**: Tap-to-mine mechanics with satisfying animations
- **Leaderboard System**: Real-time global and friend leaderboards
- **Referral System**: Earn rewards by inviting friends
- **Monetization**: Ad revenue, in-app purchases, giftcard redemption
- **Offline Mining**: Continue earning while away
- **Upgrade System**: Purchase mining speed, efficiency, and special tools
- **Achievements**: Unlock badges and rewards
- **Analytics**: Track retention, engagement, monetization

## Project Structure

```
mining-sim-3d/
├── backend/                 # Node.js + Express API
│   ├── src/
│   │   ├── api/            # API endpoints
│   │   ├── models/         # Database models
│   │   ├── middleware/     # Auth, logging, etc.
│   │   ├── services/       # Business logic
│   │   ├── config/         # Configuration
│   │   └── index.js        # Server entry point
│   ├── database/           # PostgreSQL schemas
│   ├── .env.example        # Environment variables template
│   ├── package.json
│   └── docker-compose.yml  # Docker setup
│
├── mobile/                  # Unity project
│   ├── Assets/
│   │   ├── Scripts/
│   │   │   ├── Game/       # Core game logic
│   │   │   ├── UI/         # UI controllers
│   │   │   ├── Network/    # API communication
│   │   │   ├── Analytics/  # Tracking
│   │   │   └── Monetization/ # Ads & IAP
│   │   ├── Scenes/         # Game scenes
│   │   ├── Prefabs/        # Reusable game objects
│   │   ├── Materials/      # 3D materials & textures
│   │   └── Resources/      # Game data & configs
│   ├── ProjectSettings/
│   └── Packages/
│
├── docs/                    # Documentation
│   ├── API.md              # API documentation
│   ├── ARCHITECTURE.md     # System design
│   ├── MONETIZATION.md     # Revenue strategy
│   └── SETUP.md            # Getting started guide
│
└── .gitignore              # Git ignore patterns
```

## Tech Stack

### Backend
- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Database**: PostgreSQL
- **Cache**: Redis
- **Auth**: JWT tokens
- **Hosting**: Docker-ready

### Mobile
- **Engine**: Unity 2022 LTS
- **Language**: C#
- **Platforms**: iOS & Android
- **3D**: Built-in Unity rendering
- **Monetization**: Unity Ads, AdMob, RevenueCat

## Getting Started

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Update .env with your configuration
docker-compose up -d  # Starts PostgreSQL & Redis
npm run dev
```

API runs on `http://localhost:3000`

### Mobile Setup
1. Open `mining/` folder in Unity 2022 LTS
2. Install required packages (UI Toolkit, 3D models)
3. Configure API endpoint in `Assets/Resources/config.json`
4. Build and run on iOS or Android

## API Endpoints

- **Auth**: POST `/api/auth/register`, `/api/auth/login`
- **Users**: GET/PUT `/api/users/:id`
- **Mining**: POST `/api/mining/mine`, GET `/api/mining/stats`
- **Leaderboard**: GET `/api/leaderboard/global`, `/api/leaderboard/friends`
- **Referrals**: POST `/api/referral/generate`, GET `/api/referral/stats`
- **Shop**: GET `/api/shop/upgrades`, POST `/api/shop/purchase`
- **Rewards**: POST `/api/rewards/redeem`, GET `/api/rewards/balance`

See [API Documentation](./docs/API.md) for full details.

## Monetization Strategy

| Channel | Share | Target |
|---------|-------|--------|
| Ad Revenue | 50-60% | $2-8 eCPM |
| In-App Purchases | 30-40% | Cosmetics, speed boosts |
| Giftcard Arbitrage | 10-20% | Redemption value |
| **Your Gross** | **40-60%** | After platform cuts |

## Roadmap

- [ ] MVP: Basic mining + profiles
- [ ] Phase 2: Ads + upgrades + leaderboard
- [ ] Phase 3: Referral system + giftcard redemption
- [ ] Phase 4: Guilds, events, battle pass
- [ ] Phase 5: Social features, streaming integration

## Development

```bash
# Backend
npm run dev          # Start dev server
npm run lint         # Check code quality
npm test             # Run tests

# Mobile
Build in Unity Editor or use:
./gradlew assembleDebug  # Android
xcodebuild -scheme Mining # iOS
```

## License

Proprietary - All Rights Reserved

## Support

For questions or issues, open a GitHub issue or contact the development team.

---

**Let's build something epic! 🚀**
