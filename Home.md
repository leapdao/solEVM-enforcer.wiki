# 🗒 Meeting Notes 🗒 

🕐 Weekly meeting (Mondays - 13:00 UTC) [on hangouts](https://hangouts.google.com/hangouts/_/calendar/ODJkajBpczc0NHJxNWd0MnAybjJmNTY5cWtAZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ.6j7d7c6k2hgl8o3ka9oljcpk0g?authuser=0). 📞 

## 📆  2018/07/16 📆 
**attendees:** [Matheus](https://github.com/mtsalenc), [Jaynti](https://github.com/jdkanani), [Anurag](https://github.com/anurag-arjun), [Sandeep](https://github.com/sandeepnailwal), [Sami](https://github.com/mrsmkl), [Esteban](https://github.com/eordano), [Alex](https://github.com/sunify), [Kosta](https://github.com/troggy), [Johba](https://github.com/johannbarbie/) 

### Introductions:
- [Matheus](https://github.com/mtsalenc) ✋ 
  - Voting projects, research into Plasma since 2017.
  - Latest code: JS implementation for stealth addresses and ring signatures with Lotion.js as Plasma chain.
  - Liveliness is a problem / looking at Swarm to fix availability problem.  

### Updates:
- [Jaynti](https://github.com/jdkanani) + [Anurag](https://github.com/anurag-arjun) + [Sandeep](https://github.com/sandeepnailwal) => **Digested Computation**  💡 
  - Integrate VM state hashing into execution after each op-code.  
  - Commit merkle tree of all steps with block to root chain.  
  => Allows to do direct challenges without binary search. 🎉   
  => Downside of potentially big performance impact. 😅   

- [Sami](https://github.com/mrsmkl) => **Stack Proofs as Unbalanced Merkle Tree**  🎉 
  - The stack proof can be an unbalanced merkle tree.  
  => Popping and pushing super easy. 🎉  
  => Probably max top 7 elements needed, rest in regular hash.  

- [Johba](https://github.com/johannbarbie/) => **General Updates**  
  - Posted 2 bounties to Gitcoin: [1](https://gitcoin.co/issue/parsec-labs/solevm-truffle/1/778), [2](https://gitcoin.co/issue/parsec-labs/solevm-truffle/2/793)  
  - More research needed into optimized proofs ([hydrated state architecture](https://docs.google.com/document/d/1uqCw1iOkqeUfsNump3sgHpYZuN5EDc0xoD3fLgclSdg)).  
  - UTXO model allows limited contract interaction.