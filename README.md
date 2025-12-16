# School of Solana Season 8 - Project Repository

![Course Completion Certificate](./pass.png)

Welcome to my journey through the **School of Solana Season 8**! 🚀

This repository contains all tasks and the final project I completed during this amazing course. Throughout this journey, I've learned the fundamentals of Solana blockchain development, from understanding core concepts to building full-stack decentralized applications. Each task represents a step forward in my understanding of blockchain technology and Rust programming.

The repository has been consolidated from multiple separate repositories into a single unified repository for easier navigation and showcase of my work.

## 📁 Repository Structure

```
ackee-s8-repo/
├── task1-BLTC-520/      # Solana Basics - Theory
├── task2-BLTC-520/      # Rust Programming Fundamentals
├── task3-BLTC-520/      # On-Chain Vault Program
├── task4-BLTC-520/      # Decentralized Twitter Program
├── task5-BLTC-520/      # Solana Security - Theory
└── program-BLTC-520/    # Final Project - Onchain Notes dApp
```

---

## 📚 Task Overview

### Task 1: Solana Basics - Theory

**Type:** Theoretical Assignment (Multiple Choice Questions)

**Objective:** Introduction to Solana blockchain fundamentals, core concepts, and ecosystem understanding.

This was my first step into the Solana ecosystem! Starting with theory might seem dry, but it laid a crucial foundation. I learned about Solana's unique architecture, how accounts and programs work, and the underlying mechanisms that make Solana fast and efficient.

**Content:**
- Multiple-choice questions covering Solana blockchain basics
- Core concepts including accounts, programs, transactions, and the Solana runtime
- Understanding of the Solana ecosystem and development environment
- Questions are answered by modifying return values in `src/main.rs`

**Technologies:** Rust (for answering questions)

**Evaluation:** Minimum 80% correct answers required

**My Experience:** 📚 This task helped me understand the "why" behind Solana's design choices. The account model, PDAs, and the runtime were all new concepts that I needed to grasp before writing my first program.

---

### Task 2: Rust Programming Fundamentals

**Type:** Programming Assignment

**Objective:** Learn Rust programming language fundamentals essential for Solana development.

Ah, Rust! Coming from other programming languages, Rust's ownership system and borrow checker were quite the challenge initially. But this task really helped me appreciate why Rust is perfect for blockchain development - memory safety without garbage collection!

**Content:**
- **Part 1: Geometric Shapes**
  - Implementation of `Rectangle` and `Circle` structs
  - Input validation and error handling
  - Trait implementation (`Shape` trait)
  
- **Part 2: Calculator**
  - Arithmetic operations implementation
  - History tracking functionality
  - Overflow and underflow handling (important for blockchain programming)

**Key Concepts:**
- Structs, Enums, Traits
- Error handling with `Result` and `Option`
- References and borrowing
- Integer overflow/underflow protection

**Technologies:** Rust

**Evaluation:** 100% test suite pass rate required

**My Experience:** 💻 This was where I really got my hands dirty with Rust. The calculator part especially taught me the importance of handling overflow/underflow - a critical lesson for blockchain development where bugs can mean real money!

---

### Task 3: On-Chain Vault Program

**Type:** Solana Program Development (Anchor Framework)

**Objective:** Build a Solana program that demonstrates core blockchain concepts including PDAs, CPIs, and account management.

This was my first real Solana program! 🎯 The excitement of deploying something to the blockchain was incredible. Learning about PDAs and CPIs through building a vault was the perfect introduction - it's like learning to drive by actually driving!

**Program Features:**
- **`initialize`** - Create a new vault with an authority
- **`deposit`** - Allow users to deposit SOL into any unlocked vault
- **`withdraw`** - Allow vault authorities to withdraw SOL from their vaults (if unlocked)
- **`toggle_lock`** - Allow vault authorities to lock/unlock their vaults

**Key Concepts Demonstrated:**
- Program Derived Addresses (PDAs)
- Cross-Program Invocations (CPIs) with System Program
- Account validation and access control
- State management on-chain
- Rent-exempt account initialization

**Technologies:** 
- Rust
- Anchor Framework (v0.31.1)
- Solana CLI (v2.2.12)

**Evaluation:** 100% test suite pass rate required

**My Experience:** 🔐 PDAs were confusing at first - why not just use regular addresses? But once I understood how they work, I realized their power. The CPI for transferring SOL was a "wow" moment - calling other programs from your program is elegant!

---

### Task 4: Decentralized Twitter Program

**Type:** Solana Program Development (Anchor Framework)

**Objective:** Build a decentralized social media application demonstrating complex state management and PDA usage.

Things got real here! 😅 Building a Twitter clone on-chain taught me so much about managing complex relationships. The hardest part was figuring out the PDA seeds for reactions and comments - I must have rewritten those derivations a dozen times!

**Program Features:**
- **`initialize_tweet`** - Create tweets with topics (up to 32 bytes) and content (up to 500 bytes)
- **`add_reaction`** - Add likes or dislikes to tweets
- **`remove_reaction`** - Remove user's own reactions from tweets
- **`add_comment`** - Add comments to tweets (up to 500 bytes)
- **`remove_comment`** - Remove user's own comments from tweets

**Key Concepts Demonstrated:**
- Complex PDA derivation with multiple seeds (topic, user, content hash)
- Multiple account relationships (tweets, reactions, comments)
- Account closure and rent reclamation
- State management for social interactions
- Preventing duplicate reactions/comments

**Technologies:**
- Rust
- Anchor Framework (v0.31.1)
- Solana CLI (v2.2.12)

**Evaluation:** 100% test suite pass rate required

**My Experience:** 🐦 This task really pushed me. Managing the relationships between tweets, reactions, and comments while ensuring no duplicates was challenging. But when all tests finally passed, the satisfaction was incredible! Learning about rent reclamation was also eye-opening - Solana's account model is truly unique.

---

### Task 5: Solana Security - Theory

**Type:** Theoretical Assignment (Multiple Choice Questions)

**Objective:** Understand Solana blockchain security mechanisms, runtime policies, and common vulnerabilities.

After building programs, learning about security felt like putting on armor. 🛡️ Understanding common vulnerabilities helped me see the programs I built through a security lens. This knowledge is absolutely critical - on-chain bugs can't be fixed with a simple update!

**Content:**
- Security mechanisms on Solana
- Runtime policies and constraints
- Common vulnerabilities in Solana programs
- Best practices for secure program development
- Questions are answered by modifying return values in `src/main.rs`

**Technologies:** Rust (for answering questions)

**Evaluation:** Minimum 80% correct answers required

**My Experience:** 🔒 This was a reality check. Seeing real-world exploits and understanding how they happen made me realize how careful you need to be when handling value on-chain. It also made me appreciate Anchor's constraints even more - they prevent so many common mistakes!

---

## 🚀 Final Project: Onchain Notes dApp

**Type:** Full-Stack Decentralized Application

**Objective:** Build a complete dApp combining Solana program development with a frontend interface, demonstrating mastery of the concepts learned throughout the course.

This is it - the big one! 🎉 My final project where I got to combine everything I learned. Building from scratch, deploying to devnet, creating a frontend, and seeing it all work together was an incredible experience. This project represents my journey from Solana newbie to someone who can build real dApps!

### Project Description

**Onchain Notes** is a decentralized notes application built on Solana that allows users to create, update, and manage notes on-chain. The application provides a simple social media-like experience where users can create notes, receive upvotes from other users, and receive tips. Each user can have one note account, identified by their wallet address.

The idea came from wanting to build something social but practical - notes that live forever on-chain, where people can interact through upvotes and tips. It's simple enough to be completed in the timeframe, but complex enough to showcase real Solana skills!

### Key Features

- **Create Notes**: Users can create a single note with up to 1024 characters of content
- **Update Notes**: Note authors can update their note content at any time
- **Upvote System**: Other users can upvote notes they like (authors cannot upvote their own notes)
- **Tipping Mechanism**: Users can tip note authors with SOL directly through the program
- **Delete Notes**: Note authors can delete their notes, reclaiming rent
- **Access Control**: Robust security ensures only authorized users can modify or delete notes

### Technical Implementation

**Program Instructions:**
1. `create_note` - Creates a new note account for the caller
2. `update_note` - Updates the content of an existing note (author only)
3. `delete_note` - Deletes a note account and reclaims rent (author only)
4. `upvote_note` - Increments the upvote count for a note (prevents self-upvoting)
5. `tip_note` - Sends SOL as a tip to the note author (prevents self-tipping)

**Architecture:**
- Uses PDAs (Program Derived Addresses) for unique note accounts per user
- Cross-Program Invocation (CPI) for SOL transfers
- Comprehensive access control and validation
- 12 comprehensive tests covering both happy and unhappy paths

**Frontend:**
- Built with React/TypeScript
- Wallet integration (Phantom, Solflare, etc.)
- Deployed on Vercel
- Live URL: https://solanaonlineblog.vercel.app/

**Deployment:**
- **Program ID:** `6CBafYtMRgRdk72FDmcLhHng7zCGfiAGi6bwnvifrsaH`
- **Network:** Solana Devnet
- **Framework:** Anchor (v0.32.1)
- **Live Frontend:** https://solanaonlineblog.vercel.app/ 🌐

**My Experience:** 🎨 This was the most challenging but also the most rewarding part. Integrating the frontend with the Solana program, handling wallet connections, and making everything look good took longer than expected. But when I finally deployed it and saw my dApp live on Vercel, interacting with my program on Solana devnet - that moment made all the debugging sessions worth it!

### Technologies Used

**Backend:**
- Rust
- Anchor Framework
- Solana Program Library

**Frontend:**
- React
- TypeScript
- @solana/web3.js
- @coral-xyz/anchor
- Vite

**Testing:**
- Anchor test framework
- TypeScript integration tests

**Deployment:**
- Solana Devnet (program)
- Vercel (frontend)

### Project Structure

```
program-BLTC-520/
├── anchor_project/
│   └── onchain_notes/    # Anchor program
│       ├── programs/
│       ├── tests/
│       └── ...
├── frontend/             # React frontend application
└── PROJECT_DESCRIPTION.md
```

---

## 🛠️ Prerequisites

To work with any of these projects, you'll need:

1. **Rust** (latest stable version)
   - Install from [rustup.rs](https://rustup.rs/)

2. **Solana CLI** (v1.18.0 or later)
   - Install: `sh -c "$(curl -sSfL https://release.solana.com/stable/install)"`

3. **Anchor Framework** (v0.31.1 or v0.32.1 depending on task)
   - Install: `cargo install --git https://github.com/coral-xyz/anchor avm --locked --force`

4. **Node.js** (v18 or later)
   - Install from [nodejs.org](https://nodejs.org/)

5. **Solana Wallet**
   - Create: `solana-keygen new`

---

## 📖 Getting Started

Each task and the final project are self-contained. Navigate to the respective directory and follow the instructions in their individual README files:

- `task1-BLTC-520/README.md`
- `task2-BLTC-520/README.md`
- `task3-BLTC-520/README.md`
- `task4-BLTC-520/README.md`
- `task5-BLTC-520/README.md`
- `program-BLTC-520/PROJECT_DESCRIPTION.md` (for final project)

---

## 📝 Notes

- This repository was consolidated from multiple separate repositories into a single unified repository
- All git histories from subdirectories have been removed
- A new git repository has been initialized at the root level
- Each task/project can be worked on independently

## 🎓 What I Learned

Throughout this course, I've grown from knowing nothing about Solana to being able to build complete decentralized applications. Here are some key takeaways:

- **Solana's Architecture** - The account model, PDAs, and how programs interact is beautifully designed
- **Rust for Blockchain** - Rust's safety guarantees are perfect for handling value on-chain
- **Anchor Framework** - Makes Solana development so much more approachable with its constraints and code generation
- **Security First** - Every line of on-chain code needs careful consideration
- **Full-Stack dApp Development** - Connecting frontend to blockchain requires understanding both worlds

The journey from Task 1's theory questions to deploying a full dApp has been incredible. Each task built on the previous one, and by the end, I could see how all the pieces fit together.

---

## 🔗 Resources

- [School of Solana](https://github.com/Ackee-Blockchain/school-of-solana)
- [Solana Documentation](https://docs.solana.com/)
- [Anchor Framework Documentation](https://www.anchor-lang.com/)
- [Solana Cookbook](https://solanacookbook.com/)

---

## 📄 License

This repository contains coursework submissions for the School of Solana Season 8 course.

---

## 👨‍💻 About

Completed as part of the **School of Solana Season 8** course by Ackee Blockchain.

This repository represents my complete journey through the School of Solana course. From learning the basics to building a full dApp, each task taught me something valuable about blockchain development and the Solana ecosystem.

Feel free to explore the code, run the tests, or even deploy the projects yourself! If you're also learning Solana, I hope this repository can serve as a helpful reference. 

---

**Happy building on Solana! 🚀**

