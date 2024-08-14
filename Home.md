# Technical Architecture

### 1. Smart Contract Layer:
* Solidity smart contract (vulnerable, upgradeable)
* OpenZeppelin libraries for Ownable and Pausable functionalities
* Proxy contract for upgradeability


### 2. Blockchain Interaction Layer:

* Web3.js or Ethers.js for interacting with the Ethereum network
* Hardhat for smart contract development, testing, and deployment


### 3. Microservices Layer:

* Exploit Detection Service (Node.js)
* Front-running Service (Node.js)
* Both services will use Web3.js/Ethers.js to interact with the blockchain


### 4. Database Layer:

* MongoDB for storing reports and analytics data


### 5. Analytics and Reporting Layer:

* Express.js API for serving analytics data
* Slither integration for vulnerability analysis


### 6. Notification System:

* NodeMailer for sending email notifications / Sendgrid