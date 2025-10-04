## Wormhole Relayer Toolkit for Polymers Protocol

The Wormhole Relayer automates the process of detecting VAAs emitted by the Polymers Protocol’s `mint_nft.rs` (when an ESG NFT is minted on Solana) and submitting them to the Ethereum `WrappedEsgNFT` contract to mint a wrapped ERC-721 NFT. The toolkit will:
- **Submit Telemetry**: Call `/api/rewards/deposit` with example inputs.
- **Mint NFT**: Trigger `mint_nft.rs` with multi-sig approval.
- **Retrieve VAA**: Subscribe to Wormhole’s Guardian network (via Spy or API).
- **Mint Wrapped NFT**: Submit the VAA to Ethereum testnet (e.g., Sepolia).

This aligns with the README’s automated test scripts and workflow diagram, particularly steps K (Emit Wormhole Message) → L (Guardians Sign VAA) → M (Ethereum: Mint Wrapped NFT). The toolkit uses the Wormhole SDK’s Relayer Engine for flexibility, as Solana → Ethereum bridging requires custom payload handling.<grok:render type="render_inline_citation"><argument name="citation_id">9</argument></grok:render>

⚠️ **Disclaimer**: This toolkit is illustrative and untested, as per the Polymers documentation. Do not deploy on mainnet without thorough testing, validation, and security audits. Wormhole relayers handle availability but not VAA integrity, which relies on Guardian signatures. Recent exploits (e.g., FEGtoken in 2024) highlight risks in payload validation; ensure `WrappedEsgNFT` enforces strict checks.<grok:render type="render_inline_citation"><argument name="citation_id">10</argument></grok:render>

---

### Toolkit Setup

The toolkit is a Node.js/TypeScript project that automates the end-to-end workflow. It assumes:
- The Polymers Solana program is deployed on devnet (`PROGRAM_ID`).
- The `WrappedEsgNFT.sol` contract is deployed on Ethereum Sepolia.
- The `/api/rewards/deposit` endpoint is running locally or hosted.

#### 1. Initialize the Project
Create a new directory for the relayer toolkit:
```bash
mkdir polymers-relayer-toolkit && cd polymers-relayer-toolkit
yarn init -y
yarn add @wormhole-foundation/sdk ethers dotenv axios @supabase/supabase-js typescript ts-node
touch relayer.ts .env package.json
```

Update `package.json`:
```json
{
  "name": "polymers-relayer-toolkit",
  "version": "1.0.0",
  "scripts": {
    "start": "ts-node relayer.ts",
    "test": "ts-node test.ts"
  },
  "dependencies": {
    "@wormhole-foundation/sdk": "^0.10.0",
    "ethers": "^5.7.0",
    "dotenv": "^16.0.0",
    "axios": "^1.4.0",
    "@supabase/supabase-js": "^2.0.0",
    "typescript": "^5.0.0",
    "ts-node": "^10.9.0"
  }
}
```

#### 2. Configure Environment (`.env`)
Add to `.env` (extends README’s variables):
```bash
# Solana
SOLANA_RPC=https://api.devnet.solana.com
PROGRAM_ID=YourSolanaProgramIdHere
WORMHOLE_PROGRAM=worm2ZoG2kUd4vFXhvjh5UUAA9nV4fV3nq3b3U8f8
SOLANA_WALLET=[your_wallet_keypair]

# Ethereum
ETHEREUM_RPC=https://sepolia.infura.io/v3/YOUR_INFURA_KEY
ETHEREUM_WORMHOLE=0x98f3c9e6E3fAce36bAAd05FE09d375Ef1464288B
WRAPPED_NFT_ADDRESS=0xYourWrappedEsgNFTAddress
WALLET_PRIVATE_KEY=your_ethereum_wallet_private_key

# Wormhole
GUARDIAN_RPC=https://guardian-mainnet.wormhole.com

# API
API_URL=http://localhost:3000/api/rewards/deposit

# Supabase
SUPABASE_URL=[your_supabase_url]
SUPABASE_KEY=[your_supabase_key]
```

#### 3. Implement the Relayer Toolkit (`relayer.ts`)
This script automates the full workflow: submitting telemetry, minting NFTs, retrieving VAAs, and submitting to Ethereum.

```typescript
import { Wormhole, ChainName, ChainId } from '@wormhole-foundation/sdk';
import { EvmPlatform } from '@wormhole-foundation/sdk-evm';
import { SolanaPlatform } from '@wormhole-foundation/sdk-solana';
import { ethers } from 'ethers';
import axios from 'axios';
import { createClient } from '@supabase/supabase-js';
import dotenv from 'dotenv';

dotenv.config();

// Initialize Supabase
const supabase = createClient(process.env.SUPABASE_URL!, process.env.SUPABASE_KEY!);

// Initialize Wormhole SDK
async function initializeWormhole() {
  return Wormhole.connect({
    rpcs: {
      [ChainName.Solana]: process.env.SOLANA_RPC!,
      [ChainName.Ethereum]: process.env.ETHEREUM_RPC!,
    },
    guardianRpc: process.env.GUARDIAN_RPC!,
    wallets: {
      [ChainName.Ethereum]: new ethers.Wallet(
        process.env.WALLET_PRIVATE_KEY!,
        new ethers.providers.JsonRpcProvider(process.env.ETHEREUM_RPC!)
      ),
    },
  });
}

// Step 1: Submit Telemetry to /api/rewards/deposit
async function submitTelemetry() {
  const telemetry = {
    amount: 1000,
    contamination: 5,
    temperature: 25,
    carbon_offset: 50,
    recyclability: 80,
  };
  try {
    const response = await axios.post(process.env.API_URL!, telemetry);
    console.log('Telemetry submitted:', response.data);
    await supabase.from('telemetry_logs').insert({ ...telemetry, status: 'submitted' });
    return response.data.deposit_id; // Assume API returns a deposit ID
  } catch (error) {
    console.error('Telemetry submission failed:', error);
    await supabase.from('errors').insert({ error: 'Telemetry submission', details: error.message });
    throw error;
  }
}

// Step 2: Trigger NFT Minting on Solana
async function triggerNftMint(depositId: string, recipient: string) {
  const params = {
    target_chain: 2, // Ethereum
    recipient: recipient.padEnd(66, '0'), // Pad to 32 bytes
    metadata_uri: 'https://example.com/nft_metadata.json',
  };
  // Simulate Anchor CLI call (replace with actual CLI or SDK)
  console.log(`Running: anchor run mint_nft --args target_chain:${params.target_chain} recipient:${params.recipient} metadata_uri:${params.metadata_uri}`);
  // Pseudo-code: Use @coral-xyz/anchor to invoke mint_nft
  const mint = 'NFT_MINT_ADDRESS'; // Replace with actual mint key
  await supabase.from('nft_mints').insert({
    deposit_id: depositId,
    mint,
    recipient,
    metadata_uri: params.metadata_uri,
  });
  return mint;
}

// Step 3: Retrieve VAA
async function retrieveVaa(mint: string) {
  // Poll Wormhole Explorer (simplified; use Spy for real-time)
  const response = await axios.get(
    `https://wormhole.com/api/v1/vaa?source_chain=solana&mint=${mint}`
  );
  const vaa = response.data.vaa; // Base64-encoded VAA
  if (!vaa) throw new Error('VAA not found');
  console.log('VAA retrieved:', vaa);
  await supabase.from('vaa_logs').insert({ mint, vaa, status: 'retrieved' });
  return Buffer.from(vaa, 'base64');
}

// Step 4: Submit VAA to Ethereum
async function submitVaaToEthereum(vaa: Buffer) {
  const wormhole = await initializeWormhole();
  const target = wormhole.getPlatform(EvmPlatform, ChainName.Ethereum);
  const contract = new ethers.Contract(
    process.env.WRAPPED_NFT_ADDRESS!,
    ['function completeTransfer(bytes encodedVaa) external'],
    target.wallet
  );
  try {
    const tx = await contract.completeTransfer(vaa, { gasLimit: 500000 });
    await tx.wait();
    console.log('Wrapped NFT minted on Ethereum:', tx.hash);
    await supabase.from('nft_bridges').insert({ tx_hash: tx.hash, status: 'completed' });
    return tx.hash;
  } catch (error) {
    console.error('VAA submission failed:', error);
    await supabase.from('errors').insert({ error: 'VAA submission', details: error.message });
    throw error;
  }
}

// Main Workflow
async function runEndToEndWorkflow(recipient: string = '0xAbc1234567890123456789012345678901234567') {
  console.log('Starting Polymers Relayer Workflow...');
  try {
    // Step 1: Submit telemetry
    const depositId = await submitTelemetry();
    
    // Step 2: Trigger NFT minting
    const mint = await triggerNftMint(depositId, recipient);
    
    // Step 3: Retrieve VAA
    const vaa = await retrieveVaa(mint);
    
    // Step 4: Submit to Ethereum
    const txHash = await submitVaaToEthereum(vaa);
    
    console.log('End-to-End Workflow Complete:', { depositId, mint, txHash });
  } catch (error) {
    console.error('Workflow failed:', error);
  }
}

// Run
runEndToEndWorkflow().catch(console.error);
```

**Explanation**:
- **Submit Telemetry**: Calls `/api/rewards/deposit` with example inputs from the README (e.g., `amount: 1000, carbon_offset: 50`). Logs to Supabase.
- **Trigger NFT Mint**: Simulates `anchor run mint_nft` (replace with Anchor SDK for programmatic invocation). Logs mint details.
- **Retrieve VAA**: Polls Wormhole Explorer (simplified; production uses Spy daemon for real-time). Logs VAA.
- **Submit VAA**: Calls `completeTransfer` on `WrappedEsgNFT.sol`. Logs Ethereum tx hash.
- **Supabase Integration**: Logs each step for analytics, aligning with the README’s `Supabase / Analytics` step.

#### 4. Run the Toolkit
```bash
yarn start
```
- Ensure the API (`http://localhost:3000/api/rewards/deposit`) is running.
- Monitor logs for telemetry submission, NFT mint, VAA retrieval, and Ethereum tx.

#### 5. Automated Testing (`test.ts`)
Add a test script to verify the workflow:
```typescript
import { runEndToEndWorkflow } from './relayer';

async function testWorkflow() {
  console.log('Running test workflow...');
  await runEndToEndWorkflow('0xTestRecipientAddress123456789012345678901234567');
}

testWorkflow().catch(console.error);
```
Run:
```bash
yarn test
```

---

### Integration with Polymers Protocol

The toolkit aligns with the README’s workflow and integration points:
- **API**: Extends `/api/rewards/deposit` (step A in workflow).
- **Compliance Scoring**: Assumes `validate_telemetry` and `calculate_compliance_score` (in `mint_nft.rs`) yield a score ≥0.5 before minting.
- **Multi-Sig**: Assumes `approve_mint.rs` handles approvals before `mint_nft.rs` (step I).
- **Wormhole Emission**: Uses `emit_wormhole_message` (step K).
- **Supabase**: Logs telemetry, mints, VAAs, and Ethereum txs (step N).
- **Ethereum**: Submits VAAs to `WrappedEsgNFT` (step M).

**Example Input** (from README):
```json
{
  "amount": 1000,
  "contamination": 5,
  "temperature": 25,
  "carbon_offset": 50,
  "recyclability": 80,
  "target_chain": 2,
  "recipient": "0xAbc1234567890123456789012345678901234567",
  "metadata_uri": "https://example.com/nft_metadata.json"
}
```

**Output**:
- Solana NFT mint: `NFT_MINT_ADDRESS`.
- VAA: Retrieved from Wormhole Explorer.
- Ethereum tx: Wrapped NFT minted on Sepolia.

---

### Testing

**Setup**:
- Deploy Polymers program on Solana devnet (`anchor deploy --provider.cluster devnet`).
- Deploy `WrappedEsgNFT.sol` on Sepolia (per README’s Hardhat instructions).
- Run `solana-test-validator` locally for initial tests.

**Scenarios** (extends README):
- **Valid Workflow**: Submit telemetry, mint NFT (score ≥0.5), retrieve VAA, mint wrapped NFT.
- **Invalid Telemetry**: Fail at `validate_telemetry` (e.g., `contamination: 50` > threshold).
- **Low Score**: No mint if `calculate_compliance_score` < 0.5.
- **VAA Failure**: Simulate missing VAA or invalid payload.
- **Ethereum Revert**: Test invalid VAA submission to `completeTransfer`.

**Commands** (from README):
```bash
# Submit telemetry
node ./api/rewards/deposit.js --amount 1000 --contamination 5 --temperature 25 --carbon_offset 50 --recyclability 80

# Mint NFT
anchor run mint_nft --args target_chain:2 recipient:0xAbc123 metadata_uri:https://example.com/nft_metadata.json

# Retrieve VAA (handled by relayer)
curl https://wormhole.com/api/v1/vaa?source_chain=solana&mint=NFT_MINT

# Submit VAA (handled by relayer)
# Verified via Etherscan
```

**Tools**:
- **Wormhole Explorer**: Track VAAs (wormhole.com/explorer).
- **Solana CLI**: `solana logs` for event debugging.
- **Etherscan**: Verify Ethereum txs.

---

### Security Considerations

- **Payload Validation**: Ensure `WrappedEsgNFT.completeTransfer` checks VAA discriminator (`0x01`) and Polymers’ `PROGRAM_ID`. Misparsed payloads led to past exploits (e.g., FEGtoken 2024).<grok:render type="render_inline_citation"><argument name="citation_id">10</argument></grok:render>
- **Replay Protection**: Wormhole’s core contract prevents VAA reuse; verify in `WrappedEsgNFT`.
- **Gas Limits**: Set `gasLimit: 500000` for Ethereum submissions; adjust based on payload size.
- **Relayer Uptime**: Use PM2 or Docker for reliability:
  ```bash
  docker run -v $(pwd)/relayer.ts:/app/relayer.ts node:18 ts-node /app/relayer.ts
  ```
- **Supabase Logging**: Log errors (e.g., failed VAA submission) to Supabase for Sentry/Slack alerts.

---

### Enhancements

- **Spy Daemon**: Replace Explorer polling with a local Spy daemon for real-time VAA subscription (see previous guide for setup).
- **Batching**: Handle multiple NFTs in one Ethereum tx to reduce gas.
- **Anomaly Detection**: Integrate TensorFlow.js (per README’s future enhancements) to validate telemetry before submission.
- **Grafana**: Visualize bridging metrics (e.g., VAA latency, tx success rate) in Supabase-fed dashboards.

---

### Directory Structure (Toolkit)
```
/polymers-relayer-toolkit
├── relayer.ts       # Main relayer script
├── test.ts          # Test workflow
├── package.json     # Dependencies
├── .env             # Configuration
```

---

### Running the Toolkit
1. Start the Polymers API (`/api/rewards/deposit`).
2. Deploy Solana program and Ethereum contract.
3. Run:
   ```bash
   yarn start
   ```
4. Test:
   ```bash
   yarn test
   ```
