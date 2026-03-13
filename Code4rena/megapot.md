                                            ISSUE 1

## Title

Governance Pool Cap Validation Checks Wrong Drawing State, Preventing Legitimate Parameter Updates for Future Drawings

Description:

The `Jackpot.setGovernancePoolCap()` function contains a validation logic bug where it validates the new governance pool cap against the current drawing's LP state instead of the next drawing's LP state which is shown here:

```javascript
    function setGovernancePoolCap(uint256 _governancePoolCap) external onlyOwner {
        if (_governancePoolCap == 0) revert JackpotErrors.InvalidGovernancePoolCap();

        uint256 oldGovernancePoolCap = governancePoolCap;
        governancePoolCap = _governancePoolCap;
        jackpotLPManager.setLPPoolCap(currentDrawingId, _calculateLpPoolCap(normalBallMax)); // Here validating with currentDrawingId
        
        emit GovernancePoolCapUpdated(currentDrawingId, oldGovernancePoolCap, _governancePoolCap);
    }
```

According to the protocol documentation, parameter changes should only affect future drawings, not the current drawing .

However, when governance attempts to set a new pool cap during Drawing A (intending it for Drawing B), the validation incorrectly checks against Drawing A's LP deposits, causing legitimate governance actions to fail.

-> All Affected Functions: The following functions all have the same validation bug where they call `setLPPoolCap(currentDrawingId, ...)` instead of validating against the next drawing's state:

setNormalBallMax()
setTicketPrice()
setLpEdgeTarget()
setReserveRatio()

## Root Cause

The root cause is in the `Jackpot.setGovernancePoolCap()` function at line:

`jackpotLPManager.setLPPoolCap(currentDrawingId, _calculateLpPoolCap(normalBallMax));`

This passes currentDrawingId to `JackpotLPManager.setLPPoolCap()`, which then validates the new cap against the current drawing's lpPoolTotal + pendingDeposits

```javascript
LPDrawingState storage currentLP = lpDrawingState[_drawingId];  
if (_lpPoolCap < currentLP.lpPoolTotal + currentLP.pendingDeposits) revert InvalidLPPoolCap();
```

Since the new governancePoolCap is intended for the next drawing (which will be initialized via Jackpot.`_setNewDrawingState()`), the validation should check against the next drawing's future state, not the current drawing's state.

=> Reproduction Scenario:

1. Initial State: Drawing 1 is active with 10M USDC in LP deposits

2. Governance Action: Governance wants to reduce the pool cap to 5M USDC for Drawing 2 (risk management decision)

3. Validation Failure: setGovernancePoolCap(5M) calls setLPPoolCap(currentDrawingId=1, 5M)

4. Incorrect Check: Validation checks 5M < 10M (Drawing 1's LP total) and reverts with InvalidLPPoolCap

5. Result: Governance cannot set the intended pool cap for Drawing 2, even though Drawing 2 will have different LP state after Drawing 1 settles

## Impact

This creates a mismatch between governance intent and protocol behavior, undermining trust in the system’s upgradeability guarantees.

- Governance Paralysis: Governance cannot reduce pool caps for future drawings when current drawings have high LP deposits, preventing legitimate risk management actions

- Violates Documented Behavior: The protocol documentation explicitly states that parameter changes only affect future drawings , but the implementation contradicts this by validating against the current drawing

- Economic Impact: If governance needs to reduce pool cap due to market conditions or risk assessment, they are blocked from doing so, potentially exposing the protocol to unintended risk levels

- Affects Multiple Functions: The same bug exists in setNormalBallMax(), setTicketPrice() , setLpEdgeTarget() , and setReserveRatio() - all call setLPPoolCap(currentDrawingId, ...)

## Recommended Mitigation:

Option 1: Validate Against Next Drawing (Recommended)

Modify `setGovernancePoolCap()` to pass `currentDrawingId + 1` instead of `currentDrawingId`:

```javascript
function setGovernancePoolCap(uint256 _governancePoolCap) external onlyOwner {  
    if (_governancePoolCap == 0) revert JackpotErrors.InvalidGovernancePoolCap();  
  
    uint256 oldGovernancePoolCap = governancePoolCap;  
    governancePoolCap = _governancePoolCap;  
    jackpotLPManager.setLPPoolCap(currentDrawingId + 1, _calculateLpPoolCap(normalBallMax)); // Fixed  
      
    emit GovernancePoolCapUpdated(currentDrawingId, oldGovernancePoolCap, _governancePoolCap);  
}
```

Option 2: Skip Validation for Future Drawings

Modify `setLPPoolCap()` to only validate when setting cap for current or past drawings:

```javascript
function setLPPoolCap(uint256 _drawingId, uint256 _lpPoolCap) external onlyJackpot() {  
    // Only validate if setting cap for current or past drawing  
    if (_drawingId <= currentDrawingId) {  
        LPDrawingState storage currentLP = lpDrawingState[_drawingId];  
        if (_lpPoolCap < currentLP.lpPoolTotal + currentLP.pendingDeposits) revert InvalidLPPoolCap();  
    }  
    lpPoolCap = _lpPoolCap;  
}
```
Apply the same fix to all affected parameter update functions.

## Proof of Concept

Put following poc in `C4PoC.spec.ts` file:

    ```javascript
    it("demonstrates setGovernancePoolCap() validation bug - validates against wrong drawing", async () => {  
      // Setup: Drawing 1 has high LP deposits (1M USDC from beforeEach)  
      const currentDrawingId = await jackpot.currentDrawingId();  
      expect(currentDrawingId).to.equal(1n);  
        
      const initialPoolCap = await jackpot.governancePoolCap();  
      console.log("Initial governance pool cap:", initialPoolCap.toString(), "USDC");  
        
      // Check current LP state for Drawing 1  
      const drawing1LPState = await jackpotLPManager.getLPDrawingState(currentDrawingId);  
      const drawing1LPTotal = drawing1LPState.lpPoolTotal + drawing1LPState.pendingDeposits;  
      console.log("Drawing 1 LP total + pending:", drawing1LPTotal.toString(), "USDC");  
        
      // Scenario: Governance wants to REDUCE pool cap for Drawing 2 (risk management)  
      // New cap: 500K USDC (less than Drawing 1's 1M LP deposits)  
      const reducedCap = usdc(500000);  
      console.log("\nGovernance wants to reduce cap to:", reducedCap.toString(), "USDC for Drawing 2");  
        
      // THE BUG: This will revert because it validates against Drawing 1's LP state  
      // even though the change is meant for Drawing 2  
      console.log("\n=== DEMONSTRATING THE BUG ===");  
      console.log("Attempting to set pool cap to 500K for Drawing 2...");  
        
      // Use expect().to.be.revertedWithCustomError() instead of try-catch  
      await expect(  
        jackpot.connect(owner.wallet).setGovernancePoolCap(reducedCap)  
      ).to.be.revertedWithCustomError(jackpotLPManager, "InvalidLPPoolCap");  
        
      console.log("✓ Reverted with InvalidLPPoolCap as expected");  
      console.log("\nWhy it reverted:");  
      console.log("- Function validates against currentDrawingId (Drawing 1)");  
      console.log("- Drawing 1 has", drawing1LPTotal.toString(), "USDC in LP deposits");  
      console.log("- New cap of", reducedCap.toString(), "USDC < Drawing 1's LP total");  
      console.log("- Validation: lpPoolCap < lpPoolTotal + pendingDeposits");  
      console.log("\nWhy this is wrong:");  
      console.log("- The cap change is meant for Drawing 2 (future drawing)");  
      console.log("- Should validate against Drawing 2's future LP state");  
      console.log("- Drawing 2 will start fresh with settled LP from Drawing 1");  
      console.log("- Documentation says: 'parameter changes only affect future drawings'");  
        
      // Now demonstrate the correct behavior if validation used next drawing's state  
      console.log("\n=== WHAT SHOULD HAPPEN ===");  
        
      // Complete Drawing 1 to see what Drawing 2's initial LP state would be  
      await usdcMock.connect(owner.wallet).transfer(buyerOne.address, usdc(1000));  
      const ticketPrice = await jackpot.ticketPrice();  
      await usdcMock.connect(buyerOne.wallet).approve(await jackpot.getAddress(), ticketPrice);  
      await jackpot.connect(buyerOne.wallet).buyTickets(  
        [{ normals: [1n, 2n, 3n, 4n, 5n], bonusball: 1n }],  
        buyerOne.address,  
        [],  
        [],  
        ethers.encodeBytes32String("test")  
      );  
        
      const drawingTime = (await jackpot.getDrawingState(currentDrawingId)).drawingTime;  
      await time.increaseTo(drawingTime);  
        
      const entropyFee = await jackpot.getEntropyCallbackFee();  
      await jackpot.connect(owner.wallet).runJackpot({ value: entropyFee });  
        
      const randomNumbers = [[10n, 20n, 25n, 28n, 30n], [5n]];  
      await entropyProvider.connect(owner.wallet).randomnessCallback(randomNumbers);  
        
      // Now Drawing 2 is initialized  
      const drawingId2 = await jackpot.currentDrawingId();  
      expect(drawingId2).to.equal(2n);  
        
      const drawing2LPState = await jackpotLPManager.getLPDrawingState(drawingId2);  
      const drawing2LPTotal = drawing2LPState.lpPoolTotal + drawing2LPState.pendingDeposits;  
      console.log("Drawing 2 actual LP total:", drawing2LPTotal.toString(), "USDC");  
        
      // Now the reduced cap would work because we're validating against Drawing 2  
      if (reducedCap >= drawing2LPTotal) {  
        await jackpot.connect(owner.wallet).setGovernancePoolCap(reducedCap);  
        console.log("✓ Successfully set reduced cap for Drawing 2");  
        console.log("\nThis proves the bug:");  
        console.log("- Same cap value (500K) that was rejected during Drawing 1");  
        console.log("- Now accepted during Drawing 2");  
        console.log("- The validation should have checked Drawing 2's state originally");  
      } else {  
        console.log("Drawing 2 LP total still too high for reduced cap");  
        console.log("But the point is: validation should check NEXT drawing, not current");  
      }  
        
      console.log("\n=== IMPACT ===");  
      console.log("1. Governance cannot reduce pool cap for risk management");  
      console.log("2. Must wait until drawing completes to adjust parameters");  
      console.log("3. Violates documented behavior: 'changes affect future drawings'");  
      console.log("4. Forces governance to affect current drawing unintentionally");  
    });    
  });  
```

=> PoC Explanation

The provided PoC demonstrates the bug by:

1. Setup: Drawing 1 has 1M USDC in LP deposits (from the test's beforeEach setup)

2. Governance Action: Attempts to reduce governance pool cap to 500K USDC for Drawing 2

3. Expected Behavior: Should succeed since the cap is intended for Drawing 2 (future drawing)

4. Actual Behavior: Reverts with InvalidLPPoolCap because validation checks Drawing 1's 1M USDC deposits

Proof: After Drawing 2 starts, the same 500K cap would be accepted (if Drawing 2's LP total is lower), proving the validation checked the wrong drawing ID

=> The PoC output shows:

```
Drawing 1 has 1M USDC in LP deposits
Governance wants 500K cap for Drawing 2
Transaction reverts because 500K < 1M Drawing 1's state
```

This violates the documented behavior that parameter changes only affect future drawings

## Links to affected code

https://github.com/code-423n4/2025-11-megapot/blob/main/contracts/Jackpot.sol#L946



                                            ISSUE 2


## Title

Payout Calculator Replacement Permanently Locks User Winnings for Settled Drawings

Description:

The `Jackpot contract::setPayoutCalculator()` function in `Jackpot.sol`:

```javascript
   function setPayoutCalculator(IPayoutCalculator _payoutCalculator) external onlyOwner {
       if (_payoutCalculator == IPayoutCalculator(address(0))) revert JackpotErrors.ZeroAddress();
       IPayoutCalculator oldPayoutCalculator = payoutCalculator;
       payoutCalculator = _payoutCalculator;

       emit PayoutCalculatorUpdated(currentDrawingId, address(oldPayoutCalculator), address(_payoutCalculator));
   }
```

It allows the owner to replace the payout calculator at any time, but `claimWinnings()` uses the current calculator reference rather than the one active during settlement.

This causes all unclaimed winnings from previous drawings to become permanently inaccessible when the calculator is changed, as the new calculator has no payout data for historical drawings

## Root Cause

The vulnerability stems from an architectural flaw in how the payout calculator reference is stored:

Global Mutable Reference: The Jackpot contract stores `payoutCalculator` as a mutable global state variable instead of per-drawing in the `DrawingState` struct.

Settlement Data Storage: When a drawing settles via `scaledEntropyCallback()`, the `calculateAndStoreDrawingUserWinnings()` function stores tier payout data in the calculator's internal `tierPayouts` mapping. This data exists ONLY in that specific calculator contract instance.

Claim Path Uses Current Reference: When users claim winnings, `claimWinnings()` queries the CURRENT payoutCalculator state variable, not the one that was active during settlement. If the calculator was changed, the new calculator returns 0 for all historical drawing tiers.

=> Attack Path

1. Drawing N settles → payout data stored in Calculator A's tierPayouts mapping

2. Owner calls setPayoutCalculator(CalculatorB)

3. User calls claimWinnings([ticketId]) for Drawing N

4. Function queries CalculatorB.getTierPayout(drawingN, tier) → returns 0

5. User receives 0 USDC, NFT is burned, funds permanently locked

## Impact:

Severity: Critical

This vulnerability results in permanent, irreversible loss of user funds with no recovery mechanism.

- Permanent Loss of User Funds: All unclaimed winnings from drawings settled under the old calculator become permanently inaccessible. For high-value jackpots, this could be millions of dollars.

- LP Pool Accounting Corruption: The settled drawing already deducted winnings from the LP pool during settlement. If users cannot claim, those funds remain in the contract but are unaccounted for in LP shares, creating permanent discrepancy.

- Referral Fee Loss: Referrers lose their referralWinShare portion since _payReferrersWinnings() is called with 0 winning amount.

- NFT Burning Without Payout: The ticket NFT is burned before the payout transfer, so users lose proof of ownership despite receiving nothing.

- Silent Failure: The transaction succeeds with no revert, transferring 0 USDC. Users may not immediately realize they've been affected.

- Protocol Invariant Violation: Violates the documented invariant that "Admin parameter changes apply to future drawings (not mid-drawing retroactive changes)." auditor-intro.md:2071-2085

- No Recovery Mechanism: No way to query the old calculator, migrate payout data, or manually override payouts for affected users.

## Recommended Mitigation:

-> Add claimWinnings view function which show all winning is claimed or not ? After that owner can set new calculator.

-> Store the payout calculator address in the DrawingState struct when the drawing is initialized:

```javascript
struct DrawingState {  
    uint256 drawingTime;  
    bool jackpotLock;  
    uint256 prizePool;  
    uint256 lpEarnings;  
    uint256 winningTicket;  
    uint8 normalBallMax;  
    uint8 bonusballMax;  
    uint256 referralWinShare;  
    IPayoutCalculator payoutCalculator; // ADD THIS  
}
```

Then modify `claimWinnings()` to use the stored calculator:

```javascript
uint256 winningAmount = winningDrawingState.payoutCalculator.getTierPayout(drawingId, tierId);
```

And set it during drawing initialization in `_setNewDrawingState()`:

```javascript
drawingState[_drawingId].payoutCalculator = payoutCalculator;
```

## Proof of Concept

Here is full runnable poc in `C4PoC.spec.ts`:

```javascript
import { ethers } from "hardhat";
import DeployHelper from "@utils/deploys";

import { getWaffleExpect, getAccounts } from "@utils/test/index";
import { ether, usdc } from "@utils/common";
import { Account } from "@utils/test";

import { PRECISE_UNIT } from "@utils/constants";

import {
  GuaranteedMinimumPayoutCalculator,
  Jackpot,
  JackpotBridgeManager,
  JackpotLPManager,
  JackpotTicketNFT,
  MockDepository,
  ReentrantUSDCMock,
  ScaledEntropyProviderMock,
} from "@utils/contracts";
import {
  Address,
  JackpotSystemFixture,
  RelayTxData,
  Ticket,
} from "@utils/types";
import { deployJackpotSystem } from "@utils/test/jackpotFixture";
import {
  calculatePackedTicket,
  calculateTicketId,
  generateClaimTicketSignature,
  generateClaimWinningsSignature,
} from "@utils/protocolUtils";
import { ADDRESS_ZERO } from "@utils/constants";
import {
  takeSnapshot,
  SnapshotRestorer,
  time,
} from "@nomicfoundation/hardhat-toolbox/network-helpers";

const expect = getWaffleExpect();

describe("C4", () => {
  let owner: Account;
  let buyerOne: Account;
  let buyerTwo: Account;
  let referrerOne: Account;
  let referrerTwo: Account;
  let referrerThree: Account;
  let solver: Account;

  let jackpotSystem: JackpotSystemFixture;
  let jackpot: Jackpot;
  let jackpotNFT: JackpotTicketNFT;
  let jackpotLPManager: JackpotLPManager;
  let payoutCalculator: GuaranteedMinimumPayoutCalculator;
  let usdcMock: ReentrantUSDCMock;
  let entropyProvider: ScaledEntropyProviderMock;
  let snapshot: SnapshotRestorer;
  let jackpotBridgeManager: JackpotBridgeManager;
  let mockDepository: MockDepository;

  beforeEach(async () => {
    [
      owner,
      buyerOne,
      buyerTwo,
      referrerOne,
      referrerTwo,
      referrerThree,
      solver,
    ] = await getAccounts();

    jackpotSystem = await deployJackpotSystem();
    jackpot = jackpotSystem.jackpot;
    jackpotNFT = jackpotSystem.jackpotNFT;
    jackpotLPManager = jackpotSystem.jackpotLPManager;
    payoutCalculator = jackpotSystem.payoutCalculator;
    usdcMock = jackpotSystem.usdcMock;
    entropyProvider = jackpotSystem.entropyProvider;

    await jackpot
      .connect(owner.wallet)
      .initialize(
        usdcMock.getAddress(),
        await jackpotLPManager.getAddress(),
        await jackpotNFT.getAddress(),
        entropyProvider.getAddress(),
        await payoutCalculator.getAddress(),
      );

    await jackpot.connect(owner.wallet).initializeLPDeposits(usdc(10000000));

    await usdcMock
      .connect(owner.wallet)
      .approve(jackpot.getAddress(), usdc(1000000));
    await jackpot.connect(owner.wallet).lpDeposit(usdc(1000000));

    await jackpot
      .connect(owner.wallet)
      .initializeJackpot(
        BigInt(await time.latest()) +
          BigInt(jackpotSystem.deploymentParams.drawingDurationInSeconds),
      );

    jackpotBridgeManager =
      await jackpotSystem.deployer.deployJackpotBridgeManager(
        await jackpot.getAddress(),
        await jackpotNFT.getAddress(),
        await usdcMock.getAddress(),
        "MegapotBridgeManager",
        "1.0.0",
      );

    mockDepository = await jackpotSystem.deployer.deployMockDepository(
      await usdcMock.getAddress(),
    );

    snapshot = await takeSnapshot();
  });

  beforeEach(async () => {
    await snapshot.restore();
    await usdcMock.connect(owner.wallet).transfer(buyerOne.address, usdc(1000)); // Provided USDC to buyers
  });

  describe("PoC", async () => {
    it("demonstrates the C4 submission's validity", async () => {});
  });

// Vulnerability
  describe("Payout Calculator Replacement Vulnerability", () => {  
    it("demonstrates permanent loss of winnings when calculator is changed after settlement", async () => {  
      // Fund buyerOne with USDC  
      await usdcMock.connect(owner.wallet).transfer(buyerOne.address, usdc(1000));  
        
      // Setup: User buys winning ticket with valid bonusball  
      const ticketInfo: Ticket[] = [  
        {  
          normals: [BigInt(1), BigInt(2), BigInt(3), BigInt(4), BigInt(5)],  
          bonusball: BigInt(1)  
        } as Ticket  
      ];  
        
      await usdcMock.connect(buyerOne.wallet).approve(await jackpot.getAddress(), usdc(10));  
        
      // CAPTURE THE RETURNED TICKET IDs  
      const ticketIds = await jackpot.connect(buyerOne.wallet).buyTickets.staticCall(  
        ticketInfo,  
        buyerOne.address,  
        [],  
        [],  
        ethers.encodeBytes32String("test")  
      );  
        
      // Now actually execute the transaction  
      await jackpot.connect(buyerOne.wallet).buyTickets(  
        ticketInfo,  
        buyerOne.address,  
        [],  
        [],  
        ethers.encodeBytes32String("test")  
      );  
        
      const ticketId = ticketIds[0]; // Use the actual ticket ID  
        
      // Advance time and settle drawing  
      await time.increase(jackpotSystem.deploymentParams.drawingDurationInSeconds);  
      const drawingState = await jackpot.getDrawingState(1);  
        
      const entropyBaseGas = (jackpotSystem.deploymentParams as any).entropyBaseGasLimit as bigint;  
      const entropyVarGas = (jackpotSystem.deploymentParams as any).entropyVariableGasLimit as bigint;  
      const entropyFee = jackpotSystem.deploymentParams.entropyFee;  
        
      await jackpot.connect(buyerOne.wallet).runJackpot({   
        value: entropyFee + ((entropyBaseGas + entropyVarGas * drawingState.bonusballMax) * BigInt(10_000_000))  
      });  
        
      // Set winning numbers to match user's ticket  
      const winningNumbers = [[BigInt(1), BigInt(2), BigInt(3), BigInt(4), BigInt(5)], [BigInt(1)]];  
      await entropyProvider.randomnessCallback(winningNumbers);  
        
      // Verify payout exists in old calculator  
      const drawingId = 1;  
      const tierId = 11;  
      const payoutBefore = await payoutCalculator.getTierPayout(drawingId, tierId);  
        
      console.log("Payout before calculator change:", ethers.formatUnits(payoutBefore, 6), "USDC");  
      expect(payoutBefore).to.be.gt(0);  
        
      // Owner deploys and sets NEW payout calculator  
      const newPayoutCalculator = await jackpotSystem.deployer.deployGuaranteedMinimumPayoutCalculator(  
        await jackpot.getAddress(),  
        usdc(1),  
        PRECISE_UNIT / 2n,  
        [true, true, true, true, true, true, true, true, true, true, true, true],  
        [  
          0n, 0n,  
          ether(0.05), ether(0.05), ether(0.05), ether(0.05),  
          ether(0.10), ether(0.10),  
          ether(0.15), ether(0.15), ether(0.15), ether(0.15)  
        ]  
      );  
        
      await jackpot.connect(owner.wallet).setPayoutCalculator(await newPayoutCalculator.getAddress());  
        
      // User attempts to claim winnings using the ACTUAL ticket ID  
      const balanceBefore = await usdcMock.balanceOf(buyerOne.address);  
      await jackpot.connect(buyerOne.wallet).claimWinnings([ticketId]); // Use captured ID  
      const balanceAfter = await usdcMock.balanceOf(buyerOne.address);  
        
      const actualPayout = balanceAfter - balanceBefore;  
        
      // CRITICAL: User receives 0 USDC despite having winning ticket  
      console.log("Actual payout received:", ethers.formatUnits(actualPayout, 6), "USDC");  
      console.log("Expected payout:", ethers.formatUnits(payoutBefore, 6), "USDC");  
      console.log("LOSS:", ethers.formatUnits(payoutBefore, 6), "USDC");  
        
      expect(actualPayout).to.equal(0);  
        
      // Verify new calculator has no data for this drawing  
      const payoutAfter = await newPayoutCalculator.getTierPayout(drawingId, tierId);  
      expect(payoutAfter).to.equal(0);  
        
      // Verify NFT was burned  
      await expect(jackpotNFT.ownerOf(ticketId)).to.be.reverted;  
        
      // Demonstrate funds are permanently locked  
      expect(payoutBefore).to.be.gt(0);  
      expect(actualPayout).to.equal(0);  
    });  
  });
});
```

## Links to affected code

https://github.com/code-423n4/2025-11-megapot/blob/main/contracts/Jackpot.sol#L1171