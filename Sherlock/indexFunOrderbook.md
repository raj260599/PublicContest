## Title

Owner Loses Control Over Fee Configuration Due to by mistake use of `onlyAuthorizedMatcher` Modifier

## Summary

Several critical fee-related configuration functions in `MarketController.sol` including `setFeeRate()`, `setTreasury()`, `setUserFeeRate()`, and `setTradeFeeRate()` are gated by the `onlyAuthorizedMatcher` modifier instead of `onlyOwner`.

This grants matchers the ability to arbitrarily modify protocol fee rates and redirect treasury flows, effectively stripping the contract owner of their intended governance authority.

## Root Cause

The `onlyAuthorizedMatcher` modifier is applied to functions that should be restricted to the contract owner.

Matchers are intended to be execution agents for trade settlement, not economic governors.

By misassigning fee governance to matchers, the protocol violates its own trust boundaries and undermines owner authority.

## Impact

1. Loss of Treasury Control: Matchers can redirect fees to any address, including malicious ones.

2. Governance Breakdown: Owner cannot restore correct fee settings or treasury routing.

3. Protocol Revenue Theft: All fees can be siphoned off without owner consent.

4. Irreversible Damage: Once fees are misconfigured, the owner has no recovery path unless matchers cooperate.

## Recommanded Mitigation

Replace `onlyAuthorizedMatcher` with `onlyOwner` on all fee-related configuration functions:

```javascript
function setFeeRate(...) external onlyOwner { ... }  
function setTreasury(...) external onlyOwner { ... }  
function setUserFeeRate(...) external onlyOwner { ... }  
function setTradeFeeRate(...) external onlyOwner { ... }  
```