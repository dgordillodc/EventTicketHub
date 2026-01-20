# 🎫 EventTicketHub

**A decentralized event ticketing platform built on Ethereum that eliminates fraud, prevents scalping abuse, and ensures transparency for organizers and attendees alike.**

[![Solidity](https://img.shields.io/badge/Solidity-0.8.24-363636?logo=solidity)](https://soliditylang.org/)
[![License](https://img.shields.io/badge/License-LGPL--3.0-blue.svg)](LICENSE)
[![EVM Compatible](https://img.shields.io/badge/EVM-Compatible-3C3C3D?logo=ethereum)](https://ethereum.org/)

---

## The Problem

Traditional ticketing systems are plagued with issues that hurt both event organizers and attendees:

- **Counterfeit tickets** cause fans to be turned away at the door
- **Scalper bots** buy out inventory in seconds, reselling at 10x the price
- **No transparency** — buyers can't verify if a ticket is legitimate
- **Opaque transfers** make it impossible to track ticket ownership history

## The Solution

EventTicketHub leverages blockchain technology to create a trustless ticketing ecosystem where every ticket is verifiable, every transfer is recorded, and fraud becomes impossible.

---

## ✨ Features

1. **🎪 Multi-Tier Tickets**: Three access levels — General, VIP, and Backstage — each with independent inventory and pricing.

2. **🔄 Event Lifecycle**: Events flow through clear states: `Draft` → `Active` → `SoldOut` → `Completed`, with cancellation support.

3. **🎟️ Ticket Operations**: Purchase, transfer to other users, and validate at entry.

4. **👥 User Registration**: All participants register with a display name for accountability.

5. **📊 Real-Time Stats**: View ticket sales, remaining inventory, and attendee lists.

---

## 📋 Contract Functions

### User Functions
| Function | Description |
|----------|-------------|
| `registerUser(address, name)` | Register on the platform |

### Event Management
| Function | Description |
|----------|-------------|
| `createEvent(organizer, name, venue, date, category)` | Create event with basic info (Step 1) |
| `setEventTickets(eventId, generalTotal, vipTotal, backstageTotal, generalPrice, vipPrice, backstagePrice)` | Configure tickets and prices (Step 2) |
| `activateEvent(eventId)` | Open for ticket sales |
| `completeEvent(eventId)` | Mark as finished |
| `cancelEvent(eventId)` | Cancel the event |

### Ticket Operations
| Function | Description |
|----------|-------------|
| `purchaseTicket(buyer, eventId, ticketType)` | Buy a ticket (0=General, 1=VIP, 2=Backstage) |
| `transferTicket(ticketId, currentOwner, newOwner)` | Transfer to another registered user |
| `useTicket(ticketId, owner)` | Mark as used at event entry |

### View Functions
| Function | Description |
|----------|-------------|
| `getEventDetails(eventId)` | Get event info (id, name, venue, date, organizer, status, category) |
| `getEventTicketInfo(eventId)` | Get ticket inventory (total and sold by type) |
| `getEventPrices(eventId)` | Get prices for all ticket types |
| `getTicketDetails(ticketId)` | Get ticket info (id, eventId, owner, type, isUsed, isValid) |
| `getUserProfile(address)` | Get user data (address, name, eventsCreated, ticketsPurchased, isRegistered) |
| `getUserTickets(address)` | Get array of ticket IDs owned by user |
| `getEventAttendees(eventId)` | Get array of attendee addresses for an event |
| `getAllEvents()` | Get array of all event IDs |
| `getPlatformStats()` | Get total events and tickets sold |
| `getTicketsRemaining(eventId, ticketType)` | Get available tickets by type |

---

## 🚀 How to Use

### 1. Deploy the Contract
1. Open [Remix IDE](https://remix.ethereum.org)
2. Create `EventTicketHub.sol` and paste the code
3. Compile with Solidity `0.8.24`
4. Deploy to Remix VM (Cancun)

### 2. Create an Event
```solidity
// Register as organizer
registerUser(0x5B38..., "Alice")

// Create event (Step 1)
createEvent(0x5B38..., "Summer Festival", "Madrid", 20250815, 0)

// Configure tickets (Step 2)
setEventTickets(1, 500, 50, 10, 75, 250, 1000)

// Open sales
activateEvent(1)
```

### 3. Purchase Tickets
```solidity
// Register buyer
registerUser(0xAb84..., "Bob")

// Buy ticket
purchaseTicket(0xAb84..., 1, 0)  // General ticket

// Use at venue
useTicket(1, 0xAb84...)
```

### 4. Transfer Tickets
```solidity
// Register new owner
registerUser(0x4B20..., "Carol")

// Transfer ticket
transferTicket(1, 0xAb84..., 0x4B20...)
```

---

## 🔒 Security

The contract implements multiple access controls:

- **eventMustExist** — Validates event exists
- **eventMustBeActive** — Only active events accept purchases
- **eventMustBeDraft** — Only draft events can be configured
- **eventNotCompleted** — Prevents modifying finished events
- **eventNotCancelled** — Prevents operations on cancelled events
- **userMustBeRegistered** — Requires platform registration

All actions emit events for off-chain monitoring.

---

## 📜 License

This project is licensed under the **LGPL-3.0-only** License.
