# SimpleStorage Smart Contract

A beginner-friendly Solidity smart contract for storing and retrieving favorite numbers. This is my first smart contract as I transition from an ASP.NET / Angular background into Web3 development.

---

## 📋 What It Does

- Store a favorite number on the blockchain
- Retrieve that number
- Add people with their names and favorite numbers
- Look up anyone's favorite number by their name

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Solidity `^0.8.19` |
| License | MIT |
| Network | EVM-compatible (Ethereum, etc.) |

---

## 📄 Contract Overview

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.19;

contract SimpleStorage { ... }
```

### State Variables

| Variable | Type | Description |
|----------|------|-------------|
| `myFavoriteNumber` | `uint256` | A single stored number (default: 0) |
| `listOfPeople` | `Person[]` | Dynamic array of people |
| `nameToFavoriteNumber` | `mapping` | Maps a name → favorite number |

### Struct

```solidity
struct Person {
    uint256 favoriteNumber;
    string name;
}
```

### Functions

| Function | Type | Description |
|----------|------|-------------|
| `store(uint256)` | `public` | Saves a new favorite number |
| `retrieve()` | `view` | Returns the stored favorite number |
| `addPerson(string, uint256)` | `public` | Adds a person to the list and mapping |

---

## 🚀 How to Deploy & Test

You can use **Remix IDE** (no setup needed) to deploy and interact with this contract:

1. Go to [remix.ethereum.org](https://remix.ethereum.org)
2. Create a new file → paste the contract code
3. Compile with Solidity `0.8.19`
4. Deploy to the **Remix VM** (local test environment)
5. Interact using the auto-generated UI buttons

---

## 💡 Key Concepts Learned

Coming from ASP.NET & Angular, here's how things map across:

| Web2 (ASP.NET) | Web3 (Solidity) |
|----------------|-----------------|
| Database field | State variable |
| `GET` endpoint | `view` function |
| `POST` endpoint | `public` function (costs gas) |
| Dictionary / HashMap | `mapping` |
| List / Array | Dynamic array `[]` |
| Class / Model | `struct` |

---

## 📚 Learning Resources

- [Cyfrin Updraft](https://updraft.cyfrin.io/) — Free Solidity course
- [Solidity Docs](https://docs.soliditylang.org/)
- [Remix IDE](https://remix.ethereum.org/)

---

## 🧑‍💻 Author

Learning Solidity — transitioning from ASP.NET & Angular into Web3 development.
