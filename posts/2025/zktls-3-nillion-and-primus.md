# Evolving zkTLS, Part 3: Nillion x Primus Labs

*Evolving zkTLS: Privacy-Preserving Computation from Decentralized Oracles*

**April 14, 2025** · Nillion  
Dimitris Mouris, Manuel Santos, Miguel de Vega and Xiang Xie

> Originally published on Nillion at [nillion.com/news/evolving-zktls-part-3-of-privacy-preserving-computation-from-decentralized-oracles/](https://nillion.com/news/evolving-zktls-part-3-of-privacy-preserving-computation-from-decentralized-oracles/). The page is offline.  
> [Archived article, April 14, 2025](https://web.archive.org/web/20250414124742/https://nillion.com/news/evolving-zktls-part-3-of-privacy-preserving-computation-from-decentralized-oracles/) · [Medium edition](https://medium.com/@jimouris/evolving-zktls-privacy-preserving-computation-from-decentralized-oracles-3dae623ea166)

[← Part 2](zktls-2-private-oracles.md) · [Series index](../../README.md#evolving-zktls-and-tlshare) · [Part 4 →](tlshare-4-mpc.md)

---

This is Part 3 of our zkTLS blog post series; check out [*Part 1*](zktls-1-problems-and-opportunities.md) and [*Part 2*](zktls-2-private-oracles.md) if you have not already read them. TLDR: Decentralized oracles technologies fall short of a true Private-to-Private solution. Public-to-Public oracles import publicly available data such as stock prices, weather forecasts, etc., into smart contracts, while Private-to-Public allow a statement about private data to be used on-chain while maintaining privacy. See our categorization below:

![Types of oracles](../../assets/tlshare-4-mpc/01.png)

To that end, ***Part 2*** explored different **Private-to-Private** decentralized oracle solutions based on MPC, FHE, TEEs, as well as combinations of them. These solutions extend zkTLS to import private data with provenance into blind computation!

In this blog post, we’re excited to announce our partnership with a leading zkTLS company, [Primus Labs](https://primuslabs.xyz), as well as showcase a demo integration between Nillion and Primus Labs.

## Demo of a Private-to-Private Decentralized Oracle

- **Primus Labs** offers a [browser extension](https://chromewebstore.google.com/detail/primus-prev-pado/oeiomhmbaapihbilkfkhmlajkeegnjhe) and a [developers hub](https://dev.primuslabs.xyz/marketplace) that allow access to different data sources (e.g., Binance, TikTok, X, etc.), fetch TLS responses, and prove statements on these responses.
- **Nillion** offers a decentralized storage system called [SecretVault](https://docs.nillion.com/build/secret-vault) that keeps sensitive data secret by storing encrypted shares across a cluster of [nilDB](https://docs.nillion.com/build/blind-modules#nildb) nodes. [nilDB](https://docs.nillion.com/build/blind-modules#nildb) enables data to be stored in an encrypted (via symmetric cryptography or HE) and/or decentralized (via MPC) way.

Combining our technologies, we can create a true Private-to-Private Decentralized Oracle (described in [*Part 2*](zktls-2-private-oracles.md)) as:

![Private-to-private decentralized oracle](../../assets/zktls-3-nillion-and-primus/02.png)

As a stepping stone, we introduce a TEE in the mix along with multiple MPC servers. After the TEE decrypts the AES-encrypted data, it uses secret sharing to securely share the sensitive data to the MPC servers. The MPC servers can now use the secret shares to perform any private computation.

![Oracle using a TEE and MPC servers](../../assets/zktls-3-nillion-and-primus/03.png)

For example, multiple clients can log into their TikTok accounts and import the “coin balance” from their accounts into SecretVault (i.e., nilDB-powered MPC Servers). SecretVault allows setting precise permissions for accessing data and performing analytics over it. In our case, we want to prevent record-level access and only allow blind aggregations, i.e., add the coin balance from multiple users and return only the sum. **Learn more in our demo**.

[Video · Nillion × Primus demo](https://web.archive.org/web/20250415023733id_/https://nillion.com/wp-content/uploads/2025/04/Nillion-x-Primus.mp4?_=1) · [YouTube](https://www.youtube.com/watch?v=428ol6iRqCI)

## Future Work on Private-to-Private Oracles

This is only the beginning! Nillion and Primus Labs are working together to build the different decentralized oracle solutions outlined in our [*Part 2 blog post*](zktls-2-private-oracles.md). After removing the TEE from the equation, the next goal is to remove the proxy and shift toward a pure MPC solution that scales with multiple verifiers – we are performing research on how to accelerate this. Stay tuned!

---

[All posts](../../README.md) · [Next → TLShare, Part 4: MPC Mode](tlshare-4-mpc.md)
