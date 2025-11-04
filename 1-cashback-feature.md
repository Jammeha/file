# Pingmoney Platform Cashback Feature Test Cases

## Test Categories

### 1. Cashback Eligibility Tests

**TC001 - Valid Transfer Cashback Calculation**

- **Test Description**: Verify cashback is calculated correctly as percentage of sending amount
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Cashback amount = (sending amount × cashback percentage) / 100
- **Priority**: High
- **Platform**: Customer Frontend

**TC002 - Country-Based Cashback Eligibility**

- **Test Description**: Verify cashback applies only for transfers from eligible countries
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Cashback applied only when sender's country matches campaign configuration
- **Priority**: High
- **Platform**: Customer Frontend

**TC003 - Currency-Based Cashback Eligibility**

- **Test Description**: Verify cashback applies only for eligible currencies
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Cashback applied only when transfer currency matches campaign configuration
- **Priority**: High
- **Platform**: Customer Frontend

**TC004 - Successful Transfer Requirement**

- **Test Description**: Verify cashback is only credited after transfer status is "delivered"
- **Feature/Bug**: Cashback Feature
- **Expected Result**: No cashback credited until transfer is successfully delivered
- **Priority**: Critical
- **Platform**: Customer Frontend

### 2. Reward Wallet Credit Tests

**TC005 - Immediate Cashback Credit**

- **Test Description**: Verify cashback is credited to Reward Wallet immediately after delivery
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Reward Wallet balance increases by cashback amount within seconds of delivery
- **Priority**: Critical
- **Platform**: Customer Frontend

**TC006 - Cashback Notification Delivery**

- **Test Description**: Verify user receives notification about cashback credit
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Push notification and/or email/SMS sent informing user of cashback
- **Priority**: Medium
- **Platform**: Customer Frontend

### 3. Admin Configuration Tests

**TC007 - Cashback Percentage Configuration**

- **Test Description**: Verify admin can set and modify cashback percentage
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Admin panel allows percentage input and saves correctly
- **Priority**: High
- **Platform**: Admin Backend

**TC008 - Country Configuration**

- **Test Description**: Verify admin can configure applicable sending countries
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Admin can select/deselect countries for cashback eligibility
- **Priority**: High
- **Platform**: Admin Backend

**TC009 - Campaign Date Configuration**

- **Test Description**: Verify admin can set start and end dates for campaigns
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Campaign validity period can be configured and enforced
- **Priority**: High
- **Platform**: Admin Backend

**TC010 - Campaign Disable/Edit Functionality**

- **Test Description**: Verify admin can disable or edit existing campaigns
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Campaign status can be changed and modifications applied
- **Priority**: Medium
- **Platform**: Admin Backend

### 4. Campaign Enforcement Tests

**TC011 - Active Campaign Requirement**

- **Test Description**: Verify cashback only applies when campaign is active
- **Feature/Bug**: Cashback Feature
- **Expected Result**: No cashback for transfers when no active campaign exists
- **Priority**: High
- **Platform**: Customer Frontend

**TC012 - Campaign Date Boundaries**

- **Test Description**: Verify cashback behavior at campaign start/end dates
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Cashback applies only within campaign validity period
- **Priority**: High
- **Platform**: Customer Frontend

**TC013 - Multiple Campaign Overlap**

- **Test Description**: Verify highest cashback rate is applied when campaigns overlap
- **Feature/Bug**: Cashback Feature
- **Expected Result**: System applies the highest applicable cashback rate
- **Priority**: Medium
- **Platform**: Customer Frontend

**TC014 - Coupon/Promo Code Exclusion**

- **Test Description**: Verify cashback is not applied when coupon/promo code is used
- **Feature/Bug**: Cashback Feature
- **Expected Result**: No cashback credited for transfers using promotional codes
- **Priority**: High
- **Platform**: Customer Frontend

### 5. Reporting and Tracking Tests

**TC015 - Reward Wallet History Logging**

- **Test Description**: Verify cashback transactions appear in user's Reward Wallet history
- **Feature/Bug**: Cashback Feature
- **Expected Result**: All cashback credits are logged with transaction details
- **Priority**: Medium
- **Platform**: Customer Frontend

**TC016 - Transfer History Cashback Display**

- **Test Description**: Verify transfer history shows associated cashback amounts
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Transfer records indicate if cashback was earned and amount
- **Priority**: Low
- **Platform**: Customer Frontend

### 6. Edge Cases and Error Handling

**TC017 - Failed Transfer No Cashback**

- **Test Description**: Verify no cashback is credited for failed/cancelled transfers
- **Feature/Bug**: Cashback Feature
- **Expected Result**: Reward Wallet unchanged for unsuccessful transfers
- **Priority**: High
- **Platform**: Customer Frontend

## Notes for Testing

- Test with various cashback percentages (0.5%, 1%, 2.5%, 5%)
- Test with different currencies and countries
- Verify decimal handling for cashback calculations
- Test timezone considerations for campaign validity periods
- Validate input sanitization in admin configuration
- Test concurrent transfer scenarios for race conditions
