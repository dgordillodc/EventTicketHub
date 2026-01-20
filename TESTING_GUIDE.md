# 🧪 Testing Guide

Complete test suite for EventTicketHub with step-by-step instructions for Remix IDE.

---

## 📋 Prerequisites

1. Open [Remix IDE](https://remix.ethereum.org)
2. Create `EventTicketHub.sol` and paste the contract code
3. Compile with **Solidity 0.8.24**
4. Deploy to **Remix VM (Cancun)**

## 🔑 Test Accounts

| Account | Address | Role |
|---------|---------|------|
| Account 1 | 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4 | David (Organizer) |
| Account 2 | 0xAb8483F64d9C6d1EcF9b849Ae677dD3315835cb2 | Gema (User) |

---

## ✅ Complete Test Suite (26 Tests)

### FASE 1: Initial State Verification

#### Test 1: Contract Deployment
| Call | Expected |
|------|----------|
| `totalEvents()` | `0` |
| `totalTickets()` | `0` |
| `nextEventId()` | `1` |
| `nextTicketId()` | `1` |

---

### FASE 2: User Registration

#### Test 2: Register User David
```solidity
registerUser(0x5B38Da6a701c568545dCfcB03FcB875f56beddC4, "David")
```
**Expected:** ✅ UserRegistered emitted

#### Test 3: Verify User Profile
```solidity
getUserProfile(0x5B38Da6a701c568545dCfcB03FcB875f56beddC4)
```
**Expected:** displayName: "David", isRegistered: true

---

### FASE 3: Event Creation

#### Test 4: Create Event "Mad Cool 2026"
```solidity
createEvent(0x5B38Da6a701c568545dCfcB03FcB875f56beddC4, "Mad Cool 2026", "Madrid", 20260710, 0)
```
**Expected:** ✅ EventCreated (eventId: 1)

#### Test 5: Verify Event Details
```solidity
getEventDetails(1)
```
**Expected:** name: "Mad Cool 2026", status: 0 (Draft)

---

### FASE 4: Ticket Configuration

#### Test 6: Configure Tickets
```solidity
setEventTickets(1, 100, 50, 10, 50, 100, 200)
```
**Expected:** ✅ Transaction mined

#### Test 7: Verify Ticket Info
```solidity
getEventTicketInfo(1)
```
**Expected:** generalTotal: 100, vipTotal: 50, backstageTotal: 10

---

### FASE 5: Event Activation

#### Test 8: Activate Event
```solidity
activateEvent(1)
```
**Expected:** ✅ EventStatusChanged (status: 1)

---

### FASE 6: Ticket Purchase

#### Test 9: Purchase General Ticket
```solidity
purchaseTicket(0x5B38Da6a701c568545dCfcB03FcB875f56beddC4, 1, 0)
```
**Expected:** ✅ TicketPurchased (ticketId: 1)

#### Test 10: Verify Ticket Details
```solidity
getTicketDetails(1)
```
**Expected:** ticketType: 0, isUsed: false, isValid: true

---

### FASE 7: Ticket Usage

#### Test 11: Use Ticket
```solidity
useTicket(1, 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4)
```
**Expected:** ✅ TicketUsed emitted

#### Test 12: Verify Ticket Used
```solidity
getTicketDetails(1)
```
**Expected:** isUsed: true

#### Test 13: Attempt Reuse (Should Fail)
```solidity
useTicket(1, 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4)
```
**Expected:** ❌ Transaction reverted

---

### FASE 8: Ticket Transfer

#### Test 14: Register User Gema
```solidity
registerUser(0xAb8483F64d9C6d1EcF9b849Ae677dD3315835cb2, "Gema")
```
**Expected:** ✅ UserRegistered

#### Test 15: Purchase VIP Ticket
```solidity
purchaseTicket(0x5B38Da6a701c568545dCfcB03FcB875f56beddC4, 1, 1)
```
**Expected:** ✅ TicketPurchased (ticketId: 2)

#### Test 16: Transfer Ticket to Gema
```solidity
transferTicket(2, 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4, 0xAb8483F64d9C6d1EcF9b849Ae677dD3315835cb2)
```
**Expected:** ✅ TicketTransferred

#### Test 17: Verify Transfer
```solidity
getTicketDetails(2)
```
**Expected:** owner: 0xAb8483F6... (Gema)

---

### FASE 8B: Query Functions

#### Test 18: Verify Event Prices
```solidity
getEventPrices(1)
```
**Expected:** ✅ generalPrice: 50, vipPrice: 100, backstagePrice: 200

#### Test 19: Verify Tickets Remaining
```solidity
getTicketsRemaining(1, 0)
```
**Expected:** ✅ 99 (100 total - 1 sold)

#### Test 20: Get David's Tickets
```solidity
getUserTickets(0x5B38Da6a701c568545dCfcB03FcB875f56beddC4)
```
**Expected:** ✅ [1, 2]

#### Test 21: Get Gema's Tickets
```solidity
getUserTickets(0xAb8483F64d9C6d1EcF9b849Ae677dD3315835cb2)
```
**Expected:** ✅ [2]

#### Test 22: Get Event Attendees
```solidity
getEventAttendees(1)
```
**Expected:** ✅ [0x5B38Da6a..., 0x5B38Da6a...]

#### Test 23: Get Platform Stats
```solidity
getPlatformStats()
```
**Expected:** ✅ eventsCount: 1, ticketsCount: 2

---

### FASE 9: Complete Event

#### Test 24: Complete Event
```solidity
completeEvent(1)
```
**Expected:** ✅ EventStatusChanged (status: 4)

---

### FASE 10: Cancel Event

#### Test 25: Create Second Event
```solidity
createEvent(0x5B38Da6a701c568545dCfcB03FcB875f56beddC4, "Primavera Sound 2026", "Barcelona", 20260605, 3)
```
**Expected:** ✅ EventCreated (eventId: 2)

#### Test 26: Cancel Event
```solidity
cancelEvent(2)
```
**Expected:** ✅ EventStatusChanged (status: 3)

---

## 📊 Test Results Summary

| # | Test | Function | Status |
|---|------|----------|--------|
| 1 | Initial state | views | ✅ |
| 2 | Register David | registerUser | ✅ |
| 3 | Verify profile | getUserProfile | ✅ |
| 4 | Create event | createEvent | ✅ |
| 5 | Verify event | getEventDetails | ✅ |
| 6 | Configure tickets | setEventTickets | ✅ |
| 7 | Verify tickets | getEventTicketInfo | ✅ |
| 8 | Activate event | activateEvent | ✅ |
| 9 | Purchase ticket | purchaseTicket | ✅ |
| 10 | Verify ticket | getTicketDetails | ✅ |
| 11 | Use ticket | useTicket | ✅ |
| 12 | Verify used | getTicketDetails | ✅ |
| 13 | Reuse fails | useTicket | ✅ FAILS |
| 14 | Register Gema | registerUser | ✅ |
| 15 | Purchase VIP | purchaseTicket | ✅ |
| 16 | Transfer ticket | transferTicket | ✅ |
| 17 | Verify transfer | getTicketDetails | ✅ |
| 18 | Verify prices | getEventPrices | ✅ |
| 19 | Tickets remaining | getTicketsRemaining | ✅ |
| 20 | David's tickets | getUserTickets | ✅ |
| 21 | Gema's tickets | getUserTickets | ✅ |
| 22 | Attendees | getEventAttendees | ✅ |
| 23 | Platform stats | getPlatformStats | ✅ |
| 24 | Complete event | completeEvent | ✅ |
| 25 | Create event 2 | createEvent | ✅ |
| 26 | Cancel event | cancelEvent | ✅ |

**Result: 26/26 tests passing (100%)**
