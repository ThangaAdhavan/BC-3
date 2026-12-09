# Supply_Chain_Transparency_for_Luxury_Goods

## Name: THANGAADHAVAN S

## Reg.no: 212225240168

## Aim

To develop a smart contract that tracks the supply chain of luxury goods, ensuring product authenticity and transparency using blockchain technology.

## Algorithm

1. The manufacturer records product creation details on the blockchain.
2. The product moves through different supply chain checkpoints.
3. The ownership of the product can be transferred securely.
4. Buyers can verify the product's authenticity using its unique product ID.

## Program

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```

## Expected Output

- A luxury good (e.g., a Rolex watch) is registered on the blockchain.
- Ownership is transferred securely at every checkpoint.
- Buyers can verify the product's authenticity before purchasing.

### Output Screenshot

![Luxury Supply Chain Output](https://github.com/RajathuraiK/Supply_Chain_Transparency_for_Luxury_Goods/raw/main/output-01.png)

## High-Level Overview

- Helps prevent counterfeit luxury goods.
- Provides transparency in the supply chain.
- Ensures secure ownership transfers.
- Demonstrates real-world blockchain applications.

## RESULT

Hence, the smart contract for tracking the supply chain of luxury goods and ensuring product authenticity was successfully developed and executed.
