# TLShare, Part 4: MPC Mode

*TLShare: Private Authenticated MPC and FHE Inputs Over TLS*

**August 7, 2025** · Medium  
Dimitris Mouris, Manuel Santos, Miguel de Vega and Andrei Lapets · [Nillion](https://nillion.com/)  
Xiang Xie · [Primus Labs](https://primuslabs.xyz/)

[Original on Medium](https://medium.com/@jimouris/tlshare-private-authenticated-mpc-and-fhe-inputs-over-tls-17dc71c33011) · [Publisher’s RSS feed](https://medium.com/feed/@jimouris)

[← Part 3](zktls-3-nillion-and-primus.md) · [Series index](../../README.md#evolving-zktls-and-tlshare) · [Part 5 →](tlshare-5-fhe.md)

---

Recall our previous blog posts in this series: [*part 1*](zktls-1-problems-and-opportunities.md), [*part 2*](zktls-2-private-oracles.md), and [*part 3*](zktls-3-nillion-and-primus.md), where we described the different types of oracles:

![Types of oracles](../../assets/tlshare-4-mpc/01.png)

Part 2 specifically explored different Private-to-Private decentralized oracle solutions based on MPC, FHE, and TEEs, as well as combinations of them. These solutions extend zkTLS to import private data with provenance into privacy-preserving computation!

***Introducing TLShare — the first family of protocols to realize a private-to-private oracle. This blog focuses on the MPC mode of TLShare.***

## Preliminaries

First, we’ll go over some background notions needed to follow the rest of this blog. If you are already comfortable with any of these (1. Shamir’s Secret Sharing, 2. Pedersen Verifiable Secret Sharing, 3. zkTLS using Garble-then-Prove), feel free to skip to the next section.

### 1. Shamir’s Secret Sharing

In 1979, Adi Shamir published his seminal paper titled [“How to Share a Secret”](https://dl.acm.org/doi/pdf/10.1145/359168.359176) where he introduced a protocol to split a secret into multiple parts (shares) so that only a threshold number **“T”** of them are needed to reconstruct the secret, but fewer than **T** reveal nothing. At a high level, the scheme encodes the secret **“s”** as the constant term of a random polynomial of degree **T–1**, and evaluates it at different points to get the shares.

> Say the secret **s = 123**, and we want to split it into 4 shares with **T = 3**. We randomly choose a degree-2 polynomial like ***F(x) = 7x² + 45x + 123***, and compute:

> ***F(1)=175, F(2)=241, F(3)=321, F(4)=415*** to get the 4 shares.

> Any 3 of them can interpolate back to recover ***F(0) = 123***, but 2 or fewer can’t learn anything about the secret.

Reconstruction uses [Lagrange interpolation](https://en.wikipedia.org/wiki/Lagrange_polynomial) to recover the polynomial (and thus the secret) from any **T** shares.

![Shamir secret sharing](../../assets/tlshare-4-mpc/02.png)

[Here’s a fun project](https://github.com/skewthreads/QR-secret-sharing) some colleagues and I did when we first learned about Shamir’s secret sharing scheme. You can split your secret into three, create a QR code for each secret with a threshold **T = 2**, print it out, and hide it in different locations. Then you can afford to lose one and you can still reconstruct your secret.

### 2. Pedersen Verifiable Secret Sharing

Pedersen Verifiable Secret Sharing (PVSS) extends Shamir’s scheme by letting participants verify that their shares are consistent with the claimed secret without revealing it. It combines Shamir Secret Sharing with Pedersen commitments (**C = gᵐ· hʳ** for a message **m**, random **r**, and generators **g** and **h**) to make the party that shares the secret (i.e., dealer) accountable and prevent them from cheating.

> Suppose the secret message **123**, shared via Shamir using ***F(x) = 123 + 45x + 7x²*** *(same as before)*.

> The dealer also creates a new hiding polynomial ***G(x) = 19 + 42x + 3x²***.

> The dealer also computes and publishes commitments to each coefficient of ***F(·)*** and ***G(·)***:

> ***C₀ = g¹²³ · h¹⁹*, *C₁ = g⁴⁵ · h⁴²*, *C₂ = g⁷ · h³***

> Each participant **i** gets the share ***(i, F(i), G(i))*** and the can verify that:

![Pedersen verifiable secret sharing](../../assets/tlshare-4-mpc/03.png)

If the above equation holds, it ensures that the dealer was honest, meaning that the share **sᵢ** matches the committed polynomial.

### 3. zkTLS using Garble-then-Prove (GtP)

[DECO](https://dl.acm.org/doi/pdf/10.1145/3372297.3417239) introduced the concept of a decentralized oracle, which allows reusing TLS data in external applications by creating a zero-knowledge proof (ZKP) over it. DECO inspired many works such as [Garble-then-Prove (GtP)](https://www.usenix.org/system/files/sec24fall-prepub-849-xie-xiang.pdf), [diStefano](https://www.ndss-symposium.org/wp-content/uploads/2025-1367-paper.pdf), [Janus](https://petsymposium.org/popets/2025/popets-2025-0028.php), [TLS-N](https://eprint.iacr.org/2017/578.pdf), [Origo](https://petsymposium.org/popets/2025/popets-2025-0069.pdf), etc. Recall from [*part 1*](zktls-1-problems-and-opportunities.md)that we refer to all these works as **private-to-public oracles**, as the resulting ZKP reveals information about the underlying data.

We focus on [GtP](https://www.usenix.org/system/files/sec24fall-prepub-849-xie-xiang.pdf) as it’s one of the most efficient private-to-public oracle protocols. GtP has highly optimized two-party protocols and transforms authenticated garbling bits (IT-MACs) into commitments. Let’s unpack what this means.

“IT-MAC” stands for information-theoretic message authentication codes and is the underlying representation of many interactive ZK protocols (and MPC — check [here](https://eprint.iacr.org/2010/514.pdf), [here](https://eprint.iacr.org/2017/030.pdf), and [here](https://eprint.iacr.org/2022/836.pdf)), one of which is [QuickSilver](https://dl.acm.org/doi/pdf/10.1145/3460120.3484556). IT-MACs can be used to authenticate Boolean and arithmetic circuits, and that’s one of the optimizations that GtP takes advantage of. First, GtP outputs IT-MACs for each bit of the TLS server’s response, and then it converts these bits into commitments.

***That’s where TLShare comes in — we connect the GtP output commitments with verifiable secret sharing so that they can be used in any downstream computation (e.g., aggregations, statistics, AI inference).***

## MPC Mode of TLShare

*Alright, let’s get to it!* TLShare is a framework that enables the extraction of data from a TLS session into secure computation techniques (MPC/FHE). TLShare operates as a private-to-private oracle, allowing data transmitted over standard TLS connections to be consumed by secure multiparty computation (MPC) or fully homomorphic encryption (FHE) systems *without any changes* from the TLS server. **TLShare enables authenticated inputs in secure computation.**

![TLShare in MPC mode](../../assets/tlshare-4-mpc/04.png)

*Overview of TLShare in MPC mode.*

In the figure above, we present an overview of TLShare, which defines the interactions between:

1. a **client**,
2. an **attestor** (the verifier in zkTLS),
3. a TLS **server**, and
4. a set of MPC **nodes**.

TLShare has two phases, the **TLS Phase** and the **Share/Encryption Phase**. The former involves the TLS handshake, the client’s query to the TLS server, and the server’s response, while the latter transforms the server’s response either to secret shares (in MPC mode) or to FHE ciphertexts (in FHE mode) along with a proof of provenance. Our goal is to ensure that the authenticated response obtained from a TLS session is not merely shared between the client and attestor, but rather securely distributed as verifiable shares to a network of MPC nodes. This distinction is important: while the client and attestor can validate the authenticity of the TLS data, private computation over that data must be carried out by the MPC nodes, who must receive verified shares of the underlying TLS response.

Recall that [GtP](https://www.usenix.org/system/files/sec24fall-prepub-849-xie-xiang.pdf) provides tools to produce authenticated commitments to the TLS response using Pedersen commitments, which are verified by the attestor (verifier) and returned to the client. To allow the client to convince others of the authenticity of a TLS response, *we need the attestor to also produce signed Pedersen commitments.* However, this is not enough to allow a distributed MPC network to verify and consume the data securely for private computation. To unlock that functionality, we need a construction that transfers the commitments and the corresponding secret shares directly to the MPC nodes in a way that maintains authenticity and allows for secure computation. Below, we present the protocol for the MPC mode of TLShare, which we describe next.

![TLShare MPC protocol](../../assets/tlshare-4-mpc/05.png)

Our insight for the TLShare protocol in MPC mode is to compose two cryptographic tools that share a common foundation: Pedersen commitments, which provide authenticated commitments to the TLS response through GtP; and Pedersen verifiable secret sharing (PVSS), which supports verifiability of shares under Pedersen commitments. This enables us to reuse the commitments generated in the TLS phase as the base commitments in the PVSS scheme.

Specifically, we treat the commitments **C₁, C₂**, … to each bit of the server’s TLS response **R = R₁, R₂, …**, as the initial commitment in a PVSS instance. The client then generates a Shamir secret-sharing polynomial for each bit of the response **R**, and sends them to each MPC node, along with commitments to all polynomial coefficients. The same is done for the randomness values **r**. Each node can then verify, using PVSS consistency checks, that its received share aligns with the attested commitment. See the full protocol in the figure above.

Keep an eye out for part 5, introducing the FHE mode of TLShare!

Special thanks to Xiao Wang from Primus Labs for his contributions to TLShare. We would also like to thank Sofia Celi for the fruitful discussions when we were kicking off this project.

---

[All posts](../../README.md) · [Next → TLShare, Part 5: FHE Mode](tlshare-5-fhe.md)
