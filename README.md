# 🎟️ TokenMaster – Event Ticketing dApp  

A **React.js + Solidity** decentralized application (dApp) for event ticketing.  
Users can **browse events, view details, and purchase tickets** directly through blockchain smart contracts.  

---

## 🔎 Preview  

![App Screenshot](src/assets/Screenshot.png)  

---

## ⚡ Technology Stack & Tools  

- **Solidity** → Writing Smart Contracts & Tests  
- **JavaScript** → React Frontend & Testing  
- [**Hardhat**](https://hardhat.org/) → Ethereum Development Framework  
- [**Ethers.js**](https://docs.ethers.io/v5/) → Blockchain Interaction  
- [**React.js**](https://reactjs.org/) → Frontend Framework  
- [**MetaMask**](https://metamask.io/) → Wallet for Blockchain Transactions  

---

## 📦 Requirements for Initial Setup  

Before running the project, ensure you have the following installed:  

- [**Node.js**](https://nodejs.org/en/) (LTS recommended)  
- [**MetaMask**](https://metamask.io/) (Browser Wallet Extension)  
- [**Git**](https://git-scm.com/)  

---

## ⚙️ Setting Up  

### 1. Clone/Download the Repository  
```bash
git clone https://github.com/FtBunny/tokenmaster.git
cd tokenmaster
```

2. **Install Dependencies**
  ```
  npm install
  ```

3. **Run Tests (Optional)**
  ```
  npx hardhat test
  ```

4. **Start Hardhat Node**
  ```
  npx hardhat node
  ```

5. **Deploy Contracts**  
  In a separate terminal:
  ```
  npx hardhat run ./scripts/deploy.js --network localhost
  ```

6. **Start Frontend**
  ```
  npm start
  ```
  The app will open at [http://localhost:3000](http://localhost:3000)

  > Make sure your MetaMask is connected to localhost 8545 (Hardhat network).

---

##  🔧 Configuration

- **Connect to the right network:**  
After deploying your smart contracts, update the **`config.json`** file in the project root with your deployed contract addresses.  

- **MetaMask Account:**  
✅ Ensure MetaMask is connected to the same network as your contracts (e.g. Hardhat localhost, Goerli, or Ethereum mainnet).


---

## 🚀 Features  

- 🎭 **Browse Events** – View all events deployed on-chain  
- 🎟️ **Buy Tickets** – Purchase event tickets using smart contracts  
- 📊 **Seat Chart** – Visual seat selection for each event  
- 🔐 **Blockchain Security** – Transactions handled via Ethereum smart contracts  

---

## 📜 License  

MIT 



