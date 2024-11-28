## Goal
We are building gossip protocol which
- fit with Cardano's consensus Ouroboros
- allow filtering traffic by topic in the style of libp2p — each consensus would happen within a single topic.

We decided to write the gossip protocol in `Haskell` to reuse the Cardano codebase and integrate better with Cardano ecosystem.

We did research for finding relevant Haskell codebases for building a gossip protocol that's compatible with Ouroboros consensus.

## References

### 1. Cardano Node P2P Networking

Repository: [IntersectMBO/ouroboros-network](https://github.com/IntersectMBO/ouroboros-network)

Overview: This is the actual networking layer used in Cardano, including their P2P implementation

Key components:

[ouroboros-network/src/Ouroboros/Network/PeerSelection](https://github.com/IntersectMBO/ouroboros-network/tree/main/ouroboros-network/src/Ouroboros/Network/PeerSelection)

[ouroboros-network-protocols/src/Ouroboros/Network/Protocol](https://github.com/IntersectMBO/ouroboros-network/tree/main/ouroboros-network-protocols/src/Ouroboros/Network/Protocol)

### 2. GossipSub Specification

Repository: [libp2p/go-libp2p/specs/pubsub/gossipsub](https://github.com/libp2p/specs/tree/master/pubsub/gossipsub)

While this is not a Haskell implementation, it's the specification we could reference for topic-based filtering

### 3. Kadena's Chainweb P2P

Repository: [kadena-io/chainweb-node](https://github.com/kadena-io/chainweb-node)

Relevance: Another Haskell implementation of P2P networking with gossip protocols
