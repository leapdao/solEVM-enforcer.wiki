# 🗒 Meeting Notes 🗒 

🕐 Weekly meeting (Mondays - 13:00 UTC) [call doc](https://hackmd.io/s/BkAX4LlEm). 📞 

## 📆  2018/09/03 📆 
**attendees:** [Jaynti](https://github.com/jdkanani), [Sami](https://github.com/mrsmkl), [Esteban](https://github.com/eordano), [Johba](https://github.com/johannbarbie/)

### Updates:
- [Jaynti] updates on hydrated state op-code execution, see [PR 9](https://github.com/parsec-labs/solevm-truffle/pull/9).
- [Kosta] Only storage tests left. Written the implementation (not committed) but hit out of gas again. see [PR 5](https://github.com/parsec-labs/solevm-truffle/pull/5).

### Questions:
- [Esteban] move meeting to 1 hours earlier ✅ 
- [Johann/Jaynti] how can state be exited?
  => Johann will write design for `exitable state object` and share with others.


## 📆  2018/07/24 📆 
**attendees:** [Jaynti](https://github.com/jdkanani), [Vaibhav](https://github.com/vaibhavchellani),[Sami](https://github.com/mrsmkl), [Alex](https://github.com/sunify), [Johba](https://github.com/johannbarbie/) 

### Updates:
- [kosta / johann] update on off-chain executor, see PR.
- [johann] hydrated state architecture
  - tasks are independent, can be started on already
  - Jaynti: will work on this till next week

### Questions:
- how likely can we use [EIP726](https://github.com/ethereum/EIPs/issues/726)?
  - needs to be implemented in all clients => like months/years away.
- how to design contract exit games? [Contract Shell Exit Proposal](https://hackmd.io/9qtiywPDSBqwQvhxTrnG3Q)
  - open problem: when should exits be possible?


## 📆  2018/07/16 📆 
**attendees:** [Matheus](https://github.com/mtsalenc), [Jaynti](https://github.com/jdkanani), [Vaibhav](https://github.com/vaibhavchellani), [Ashish](https://github.com/ashishrp), [Sami](https://github.com/mrsmkl), [Esteban](https://github.com/eordano), [Alex](https://github.com/sunify), [Kosta](https://github.com/troggy), [Johba](https://github.com/johannbarbie/) 

### Introductions:
- [Matheus](https://github.com/mtsalenc) ✋ 
  - Voting projects, research into Plasma since 2017.
  - Latest code: JS implementation for stealth addresses and ring signatures with Lotion.js as Plasma chain.
  - Liveliness is a problem / looking at Swarm to fix availability problem.  

### Updates:
- [Jaynti](https://github.com/jdkanani) => **Digested Computation**  💡 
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