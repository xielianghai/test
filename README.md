# ERC3643 RWA Platform Demo

A comprehensive, clickable demo for Real World Asset (RWA) tokenization based on the ERC3643 (T-REX) protocol.

## Features

### 1. Asset Issuance (资产发行)
- Multi-step token creation wizard
- Compliance rule configuration
- ONCHAINID identity requirements setup
- Claim issuer management
- Contract deployment simulation

### 2. Asset Management (资产管理)
- Token minting and burning
- Forced transfers (agent operations)
- Address freezing/unfreezing
- Pause/unpause trading
- Multi-token portfolio view

### 3. Real-time Monitoring (实时监控)
- Live transaction feed
- Event timeline
- Transaction filtering by token/type
- Compliance alerts
- Failed transfer tracking

### 4. Compliance Management (合规管理)
- Compliance module status
- Country/region restrictions
- Compliance reports
- Module activation/deactivation

### 5. Identity Verification (身份验证)
- ONCHAINID integration
- Trusted claim issuers management
- Claim topics registry
- Pending identity approvals

### 6. Holder Management (持有人管理)
- Holder directory with search
- Distribution analytics
- Holder type breakdown
- Export functionality

## ERC3643 Protocol Components

This demo simulates the following ERC3643 smart contracts:

- **Token Contract**: The security token implementing transfer restrictions
- **Identity Registry**: Stores verified investor identities
- **Identity Registry Storage**: Persistent storage for identities
- **Trusted Issuers Registry**: Approved claim issuers
- **Claim Topics Registry**: Required claim types
- **Compliance Contract**: Modular compliance rules

## Quick Start

Simply open `index.html` in a web browser to run the demo.

```bash
# Using Python
python -m http.server 8080

# Using Node.js
npx serve .

# Or just open directly
open index.html
```

## Technology Stack

- HTML5 / CSS3
- Vanilla JavaScript
- Tailwind CSS (CDN)
- Chart.js for analytics
- Font Awesome icons

## License

MIT
