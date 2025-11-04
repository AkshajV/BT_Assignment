# Supply Chain Tracking on Blockchain

An end‑to‑end supply chain tracker built with Solidity smart contracts. The system models manufacturers, distributors, and retailers, enforces role‑aware permissions, and captures the full product journey on chain.

## Problem Statement

A company needs to follow goods as they move through different participants. Each party should only see what their role permits, and the ledger must capture:
- Product creation events
- Shipment transfer events  
- Receipt events

## Features

### Core Functionality
- **Multi-Participant Network**: Manufacturers, distributors, and retailers supported
- **Product Lifecycle Tracking**: From creation to hand‑off at retailer
- **Shipment Management**: Create, transfer, receive with status updates
- **Product History**: Query a product’s full shipment trail
- **Role-Based Access Control**: Actions limited by participant role
- **Event Logging**: Every action emits events for auditability
- **Consensus & Immutability**: Prevents unauthorized ledger changes

### Smart Contract Features
- **Participant Registration**: Admin registers manufacturers, distributors, retailers
- **Product Creation**: Restricted to manufacturers
- **Shipment Flow Validation**: Enforces Manufacturer → Distributor → Retailer flow
- **Status Tracking**: CREATED → IN_TRANSIT → RECEIVED
- **Timestamp Recording**: Immutable event times on chain
- **Access Control**: Only registered actors can view/manipulate data

## Architecture

### Participant Roles
```
┌─────────────────┐
│  MANUFACTURER   │ ─── Creates Products
│                 │ ─── Ships to Distributor/Retailer
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│   DISTRIBUTOR   │ ─── Receives from Manufacturer
│                 │ ─── Ships to Retailer
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│    RETAILER     │ ─── Receives from Distributor/Manufacturer
│                 │ ─── Final destination
└─────────────────┘
```

### Shipment Lifecycle
```
CREATED → IN_TRANSIT → RECEIVED
   ↑            ↑           ↑
   │            │           │
Shipment    Transfer    Receive
Created     by Sender   by Recipient
```

## Project Structure

```
bt/
├── SupplyChain.sol           # Main smart contract
├── hardhat.config.js          # Hardhat configuration
├── package.json               # Node.js dependencies
├── scripts/
│   └── deploy.js              # Deployment script
└── test/
    └── SupplyChain.test.js    # Comprehensive test suite
```

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Hardhat

### Installation

1. **Install Dependencies**
```bash
npm install
```

2. **Compile Smart Contract**
```bash
npx hardhat compile
```

3. **Run Tests**
```bash
npx hardhat test
```

4. **Deploy to Local Network**
```bash
# Terminal 1: Start local blockchain
npx hardhat node

# Terminal 2: Deploy contract
npx hardhat run scripts/deploy.js --network localhost
```

## Usage Examples

### 1. Register Participants

```javascript
// Admin registers participants
await supplyChain.registerParticipant(
    manufacturerAddress,
    "ABC Manufacturing",
    1  // Role.MANUFACTURER
);

await supplyChain.registerParticipant(
    distributorAddress,
    "XYZ Distributors",
    2  // Role.DISTRIBUTOR
);

await supplyChain.registerParticipant(
    retailerAddress,
    "RetailCo",
    3  // Role.RETAILER
);
```

### 2. Create Product (Manufacturer Only)

```javascript
// Manufacturer creates a product
const tx = await supplyChain.connect(manufacturer).createProduct("Premium Widget");
const receipt = await tx.wait();

// Product ID is returned
const productId = 1;
```

### 3. Create and Track Shipment

```javascript
// Manufacturer ships to distributor
await supplyChain.connect(manufacturer).createShipment(productId, distributorAddress);

// Transfer shipment (mark as in transit)
await supplyChain.connect(manufacturer).transferShipment(1);

// Distributor receives shipment
await supplyChain.connect(distributor).receiveShipment(1);
```

### 4. Query Product History

```javascript
// Get all shipments for a product
const shipmentIds = await supplyChain.getProductHistory(productId);

// Get detailed shipment information
for (let shipmentId of shipmentIds) {
    const shipment = await supplyChain.getShipment(shipmentId);
    console.log(`Shipment from ${shipment.fromName} to ${shipment.toName}`);
    console.log(`Status: ${shipment.status}`);
}
```

### 5. Complete Lifecycle Example

```javascript
// 1. Register all participants
await supplyChain.registerParticipant(mfgAddress, "ABC Manufacturing", 1);
await supplyChain.registerParticipant(distAddress, "XYZ Distributors", 2);
await supplyChain.registerParticipant(retailerAddress, "RetailCo", 3);

// 2. Manufacturer creates product
await supplyChain.connect(manufacturer).createProduct("Widget A");

// 3. Ship: Manufacturer → Distributor
await supplyChain.connect(manufacturer).createShipment(1, distAddress);
await supplyChain.connect(manufacturer).transferShipment(1);
await supplyChain.connect(distributor).receiveShipment(1);

// 4. Ship: Distributor → Retailer
await supplyChain.connect(distributor).createShipment(1, retailerAddress);
await supplyChain.connect(distributor).transferShipment(2);
await supplyChain.connect(retailer).receiveShipment(2);

// 5. Query complete history
const history = await supplyChain.getProductHistory(1);
console.log(`Product passed through ${history.length} shipments`);
```

## Test Coverage

The test suite covers:

- [x] Contract deployment
- [x] Participant registration (all roles)
- [x] Product creation
- [x] Shipment creation and validation
- [x] Transfer and receipt operations
- [x] Access control enforcement
- [x] Role-based permissions
- [x] Complete lifecycle simulation
- [x] Consensus and data integrity
- [x] Error handling and edge cases

Run tests:
```bash
npx hardhat test
```

Expected output:
```
  SupplyChain Contract
    Deployment
    Participant Registration
    Product Creation
    Shipment Creation
    Shipment Transfer and Receipt
    Complete Product Lifecycle
    Access Control
    Consensus and Data Integrity

  31 passing
```

## Security Features

### Access Control
- **Role-Based Permissions**: Only authorized roles can perform specific actions
- **Registration Required**: All participants must be registered by admin
- **Sender/Recipient Validation**: Only authorized parties can transfer/receive shipments

### Consensus Mechanisms
- **Blockchain Immutability**: All transactions are immutable once confirmed
- **Event Logging**: Complete audit trail via blockchain events
- **Timestamp Verification**: All events include block timestamps
- **State Validation**: Smart contract enforces valid state transitions

### Prevented Attacks
- Unauthorized product creation
- Invalid shipment flows (e.g., Retailer -> Manufacturer)
- Duplicate participant registration
- Unauthorized data access
- Double-spending/double-transfer
- Status manipulation

## Hyperledger Fabric Integration

### Adapting for a Fabric Network

This implementation targets Solidity (EVM). To port the idea to Hyperledger Fabric:

#### 1. **Chaincode Development** (Instead of Solidity)
Convert to Go/Node.js chaincode:
```go
// Fabric chaincode equivalent
func (s *SmartContract) CreateProduct(ctx contractapi.TransactionContextInterface, 
    productName string) error {
    // Implementation
}
```

#### 2. **Channel Setup** (Private Communication)
```bash
# Create channels for private communication
peer channel create -o orderer.example.com:7050 -c manufacturer-distributor
peer channel create -o orderer.example.com:7050 -c distributor-retailer
```

#### 3. **Organization Setup**
```yaml
# Network configuration
Organizations:
  - &Manufacturer
      Name: ManufacturerMSP
      ID: ManufacturerMSP
  - &Distributor
      Name: DistributorMSP
      ID: DistributorMSP
  - &Retailer
      Name: RetailerMSP
      ID: RetailerMSP
```

#### 4. **Deployment Steps**
```bash
# Package chaincode
peer lifecycle chaincode package supplychain.tar.gz --path ./chaincode

# Install on each peer
peer lifecycle chaincode install supplychain.tar.gz

# Approve for each organization
peer lifecycle chaincode approveformyorg --channelID mychannel --name supplychain

# Commit chaincode
peer lifecycle chaincode commit --channelID mychannel --name supplychain
```

## Smart Contract Functions

### Admin Functions
- `registerParticipant(address, name, role)` - Register new participant

### Manufacturer Functions
- `createProduct(name)` - Create new product
- `createShipment(productId, recipient)` - Ship to distributor/retailer
- `transferShipment(shipmentId)` - Mark shipment as in transit

### Distributor Functions
- `createShipment(productId, recipient)` - Ship to retailer
- `transferShipment(shipmentId)` - Mark shipment as in transit
- `receiveShipment(shipmentId)` - Receive shipment from manufacturer

### Retailer Functions
- `receiveShipment(shipmentId)` - Receive shipment from distributor/manufacturer

### Query Functions (All Registered Participants)
- `getProduct(productId)` - Get product details
- `getShipment(shipmentId)` - Get shipment details
- `getProductHistory(productId)` - Get all shipments for a product
- `getParticipant(address)` - Get participant information
- `isAuthorized()` - Check if caller is authorized

## Task Completion Checklist

- **Task i**: Outlined Fabric-style network with 3+ organizations
- **Task ii**: Described chaincode for product creation, shipment events, queries
- **Task iii**: Modeled private communications via role-based permissions
- **Task iv**: Simulated end‑to‑end flow manufacturer → retailer
- **Task v**: Showed how access control and consensus prevent unauthorized changes
