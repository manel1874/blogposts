# TLShare, Part 5: FHE Mode

*TLShare: Private Authenticated MPC and FHE Inputs Over TLS*

**August 18, 2025** · Medium  
Dimitris Mouris, Manuel Santos, Miguel de Vega and Andrei Lapets · [Nillion](https://nillion.com/)  
Xiang Xie · [Primus Labs](https://primuslabs.xyz/)

[Original on Medium](https://medium.com/@jimouris/tlshare-private-authenticated-mpc-and-fhe-inputs-over-tls-96e426968cd9) · [Publisher’s RSS feed](https://medium.com/feed/@jimouris)

[← Part 4](tlshare-4-mpc.md) · [Series index](../../README.md#evolving-zktls-and-tlshare) · [Part 6 →](tlshare-6-applications.md)

---

Recall our previous blog posts in this series: [*part 1*](zktls-1-problems-and-opportunities.md), [*part 2*](zktls-2-private-oracles.md), [*part 3*](zktls-3-nillion-and-primus.md), and [*part 4*](tlshare-4-mpc.md)*,* where we described the different types of oracles:

![Types of oracles](../../assets/tlshare-4-mpc/01.png)

Part 2 specifically explored different Private-to-Private decentralized oracle solutions based on MPC, FHE, and TEEs, as well as combinations of them. These solutions extend zkTLS to import private data with provenance into privacy-preserving computation! In [*part 4*](tlshare-4-mpc.md), we talked about the MPC protocol.

***Introducing TLShare with FHE— the first family of protocols to realize a private-to-private oracle. This blog focuses on the FHE modes of TLShare.***

## Preliminaries

First, we’ll go over some background notions needed to follow the rest of this blog. If you are already comfortable with any of these (1. the CGGI and Regev’s LWE encryption schemes, 2. non-interactive zero-knowledge (NIZK) proofs of valid CGGI encryption, 3. the QuickSilver protocol, 4. zkTLS using Garble-then-Prove (GtP)), feel free to skip to the next section.

### 1. Fully homomorphic encryption (FHE)

Fully homomorphic encryption (FHE) enables computation directly on encrypted data, supporting arbitrary encrypted additions and multiplications without the need to decrypt intermediate results. Modern FHE constructions rely on the hardness of the Learning With Errors (LWE) problem or its ring-based variant, RLWE, which encrypt messages using noisy inner products. The LWE problem, introduced by Regev, is based on the difficulty of recovering a secret **s** given samples of the form **b = A · s + e**, where **A** is a public matrix, **s** is a secret vector, and **e** is a small noise vector. LWE-based FHE schemes support both addition and multiplication over encrypted data:

![Homomorphic addition and multiplication](../../assets/tlshare-5-fhe/02.png)

**Regev Scheme.**[**¹**](https://dl.acm.org/doi/abs/10.1145/1568318.1568324) Choose the dimension of the secret-key n, the ciphertext modulus q, and a noise distribution χ (e.g., discrete Gaussian) based on a security parameter λ. The Regev encryption scheme is defined as follows:

![Regev encryption](../../assets/tlshare-5-fhe/03.png)

Subsequent work improved on Regev’s initial scheme by decreasing the size of the public key:

![LPR encryption](../../assets/tlshare-5-fhe/04.png)

*LPR scheme **²**.*

**Chillotti–Gama–Gentry–Izabachene (CGGI) Scheme.³** Encrypted operations result in noise growth, which eventually prevents decryption. To allow for unlimited encrypted operations, a technique called bootstrapping resets ciphertext noise down to minimal levels. The schemes by Ducas–Micciancio (DM) and Chillotti–Gama–Gentry–Izabachene (CGGI) (also known as TFHE) allow evaluating arbitrary univariate functions during bootstrapping, further enhancing the capabilities of these schemes as they can be used to replace a series of additions and multiplications. Currently, CGGI has the most efficient bootstrapping in terms of latency and is thus the cryptosystem we use as one of our back-ends. Let us recall the CGGI scheme in more detail:

![CGGI encryption](../../assets/tlshare-5-fhe/05.png)

*For more details, refer to our* [*TLShare paper*](https://eprint.iacr.org/2025/1434)*, as well as the* [*Regev¹*](https://arxiv.org/pdf/2401.03703)*,* [*LPR²*](https://eprint.iacr.org/2012/230.pdf)*, and* [*CGGI³*](https://eprint.iacr.org/2018/421.pdf) *papers.*

### 2. Non-interactive zero-knowledge (NIZK) proofs of valid CGGI encryption using Vector Commitments

Non-interactive zero-knowledge proofs (NIZKs) are a type of cryptographic proof that allows a prover to convince a verifier that a statement is true without revealing any information beyond the validity of the claim and without requiring back-and-forth communication. Unlike interactive zero-knowledge proofs, where the verifier can challenge the prover with multiple queries, a NIZK uses a single proof, often made possible by a common reference string or random oracle.

Vector commitments (VCs) allow a sender to commit to an ordered sequence **w** = (w₁, …, wₙ) and later open the value at a specific position *i* along with a proof that wᵢ is indeed the committed message at that index. Libert⁴ introduced NIZKs proving the validity of ring LWE ciphertexts and public keys using VCs. One of the key advantages of VCs is that the size of the commitment remains constant, regardless of the size of the vector.

![Vector commitments](../../assets/tlshare-5-fhe/06.png)

In TLShare, we focus on the vector commitment scheme from Libert⁴, which is based on bilinear pairings and includes the additional functionality of proving inner product relations. We define this as two functions: **CGGI.Prove** and **CGGI.Verify**.

*For more details about VCs over pairings, refer to our* [*TLShare paper*](https://eprint.iacr.org/2025/1434) *as well as* [*Libert’s ⁴ paper*](https://eprint.iacr.org/2023/800.pdf)*.*

### 3. Interactive zero-knowledge (IZK) proofs with QuickSilver

QuickSilver is an interactive zero-knowledge (IZK) protocol that uses information-theoretic message authentication codes (IT-MACs) to authenticate both Boolean and arithmetic circuits, a technique also widely used in MPC. Τhe verifier holds a global secret key Δ and a local key **K[x]**, while the prover holds a bit x along with a corresponding MAC tag defined as **M[x] = K[x] + x · Δ**. Using IT-MACs, the prover commits to its witness and to all intermediate wire values of the circuit, then interactively evaluates the circuit with the verifier to derive IT-MACs on the outputs. We denote such authenticated shares as **&lt;&lt;x&gt;&gt;**, where the prover holds **(x, M[x])** and the verifier holds **(K[x], Δ)**.

QuickSilver proves circuit satisfiability by verifying that all gate computations are consistent, using batched multiplication checks to ensure correctness. This design yields strong efficiency: the prover’s work is close to that of simply evaluating the circuit, and communication complexity is essentially constant per multiplication gate, making the protocol highly scalable.

*For more details about the protocol, check out the* [*QuickSilver paper.*](https://eprint.iacr.org/2021/076.pdf)⁵

### 4. zkTLS using Garble-then-Prove (GtP)

Please refer to [*part 4*](tlshare-4-mpc.md)for a description of GtP and the TLS phase of TLShare.

## FHE Modes of TLShare

*That was a long intro, let’s get to the protocols!* TLShare is a framework that enables the extraction of data from a TLS session into secure computation techniques (MPC/FHE). TLShare operates as a private-to-private oracle, allowing data transmitted over standard TLS connections to be consumed by secure multiparty computation (MPC) or fully homomorphic encryption (FHE) systems *without any changes* from the TLS server. **TLShare enables authenticated inputs in secure computation.**

![TLShare in FHE mode](../../assets/tlshare-5-fhe/07.png)

*Overview of TLShare in FHE mode.*

In the figure above, we present an overview of TLShare, which defines the interactions between:

1. a **client**,
2. an **attestor** (the verifier in zkTLS),
3. a TLS **server**, and
4. an FHE **node** (i.e., untrusted cloud service provider running the FHE computation).

TLShare has two phases: the **TLS Phase** and the **Share/Encryption Phase**. The former involves the TLS handshake, the client’s query to the TLS server, and the server’s response, while the latter transforms the server’s response either to secret shares (in MPC mode) or to FHE ciphertexts (in FHE mode) along with a proof of provenance. For the MPC protocol, see [*part 4*](tlshare-4-mpc.md). Our goal is to ensure that the authenticated response obtained from a TLS session is not merely shared between the client and attestor, but rather securely distributed as verifiable ciphertexts to an FHE node. This distinction is important: while the client and attestor can validate the authenticity of the TLS data, private computation over that data must be carried out by the FHE node, which must receive verified ciphertexts of the underlying TLS response.

### 1) TLShare: FHE Mode with NIZK

Recall that [GtP](https://www.usenix.org/system/files/sec24fall-prepub-849-xie-xiang.pdf) provides tools to produce authenticated commitments to the TLS response using Pedersen commitments, which are verified by the attestor (verifier) and returned to the client. To allow the client to convince others of the authenticity of a TLS response, *we need the attestor to also produce signed Pedersen commitments.* However, this is not enough to allow an FHE node to verify and consume the data securely for private computation. To unlock that functionality, we need a construction that transfers the commitments and the corresponding ciphertexts directly to the FHE node in a way that maintains authenticity and allows for secure computation. Below, we present the protocol for the FHE mode of TLShare, which we describe next.

![TLShare FHE protocol](../../assets/tlshare-5-fhe/08.png)

Our insight for the TLShare protocol in FHE mode with NIZK is to compose two cryptographic tools that share a common foundation: Pedersen commitments, which provide authenticated commitments to the TLS response through GtP; and [Libert’s ⁴](https://eprint.iacr.org/2023/800.pdf) NIZK, which proves the validity of ring LWE ciphertexts and public keys using VCs. **Unfortunately,** **these two are incompatible.** Libert’s NIZK proves that a tuple **(a₁, …, aₙ, b)** is a valid CGGI encryption of a plaintext **μ** under an encryption key. It exploits the algebraic structure of VCs to prove inner product relations between a secret vector (containing the message, encryption randomness, and noise) and a public vector (containing the public key and output ciphertext).

In the TLS phase, the server, client, and attestor jointly run GtP which results in both the client and the attestor receiving Pedersen commitments to the bits of the TLS payload **R**. To enable external verification of the CGGI encryption, the attestor signs the committed response in a signature σ and forwards it to the client in step 2 of the protocol figure above. In step 3, the client sends σ along with the commitments to the node, which, in turn, verifies it in step 4. The encryption phase involves only one-way communication from the client to the FHE node. At this stage, the client locally generates the required proofs: the NIZK argument for valid CGGI encryption (step 5.a) and the NIZK argument of vector membership (step 5.b). The former NIZK, **CGGI.Prove** outputs a vector commitment Vⱼon the jth bit of the response **R** along with the proof and the randomness for the VC. The problem is how to establish the consistency between the **encrypted value** and the **TLS payload R,** since the commitments we have from the TLS Phase through GtP are Pedersen and thus incompatible with Vⱼ. This is what **VM.Prove** solves for.

The client uses Vⱼ(from the CGGI valid encryption) and C (from the TLS phase) as the commitment for our vector membership, establishing that the binary plaintext **μ** of CGGI ciphertext with vector commitment Vⱼ( is the same as the response **R** committed using Pedersen commitment C, without revealing **R** or **μ**.

*Take a look at our* [*paper*](https://eprint.iacr.org/2025/1434) *for more details about our VM proof and the whole TLShare protocol with NIZK.*

### 2) TLShare: FHE Mode with IZK

We now describe the second TLShare FHE protocol, one using interactive zero-knowledge (IZK) to securely encrypt a TLS payload message **R** into an FHE ciphertext. We focus on an LPR-style variant of Regev’s LWE scheme with ciphertext and plaintext moduli q and p, and public key encryption of a message μ:

![Proof of correct encryption](../../assets/tlshare-5-fhe/09.png)

*Fig. 1*

under public key **(A, y)**, where ∆ = q/p is the scaling factor between plaintext and ciphertext spaces, r is a binary randomness vector, e and e0 are noise samples from a discrete Gaussian distribution.

At a high level, our FHE mode with IZK protocol derives authenticated shares (i.e., IT-MACs) of the server’s private response from the TLS phase. Then, we compose it with an IT-MAC-based IZK protocol to prove the validity of an LWE encryption circuit. We use the QuickSilver protocol (see preliminaries) together with the GtP framework to achieve a constant number of rounds and a communication overhead near one field element per multiplication gate. Our full IZK protocol is summarized below:

![TLShare interactive proof protocol](../../assets/tlshare-5-fhe/10.png)

At a high level, the idea here is to express the public key FHE encryption as an arithmetic circuit in QuickSilver and then use the IT-MACs of the GtP to continue the computation after the TLS phase is done. In our previous protocols (MPC in [*part 4*](tlshare-4-mpc.md), and FHE with NIZK), in the TLS phase the GtP protocol outputs Pedersen commitments of the TLS payload **R**. These Pedersen commitments are computed over IT-MAC shares of **R** through a conversion protocol. In our IZK protocol, we avoid this conversion  
and directly extract the IT-MACs of **R** (i.e., denoted **⟨⟨R⟩⟩** in the figure above) from GtP, as outlined in step 1. Next, we use **⟨⟨R⟩⟩** as part of the private witness of a circuit that proves the validity of LWE encryption in zero-knowledge.

For each bit of the response message **R**, we proceed as follows. In step 2.a, the client locally generates any randomness needed for the equation in Fig. 1, specifically, **r**, **e**, and **e0**. Next, in 2.b, the client and the attestor generate  
authenticated shares of the aforementioned elements **⟨⟨r⟩⟩**, **⟨⟨e⟩⟩**, **⟨⟨e0⟩⟩**. To prove the validity of encryption **(a, b)** from Fig. 1, our circuit takes **(⟨⟨r⟩⟩, ⟨⟨Rj ⟩⟩, ⟨⟨e⟩⟩, ⟨⟨e0⟩⟩)** (generated in the two previous steps) as witness  
and checks the following in step 2.c:

- **⟨⟨Rj ⟩⟩** lies in the valid plaintext range [0, p).
- Each coordinate of **⟨⟨r⟩⟩** is binary.
- Notably, the expression **⟨⟨ri⟩⟩·(1−⟨⟨ri⟩⟩)** yields 0 if and only if r ∈ {0, 1}.
- All noise terms ei satisfy **|⟨⟨ei⟩⟩| ≤ 6 · stdev** for i = [0, n].
- The ciphertext **(a, b)** matches the equation in Fig. 1.

Then, after verifying the validity of (**a**, b), the attestor signs the ciphertext and sends it to the client (step 2.d), which subsequently forwards it to the FHE node (step 2.e). Finally, the node verifies the signature, which guarantees that the value under the ciphertext comes from a TLS connection that the attestor verified.

*Take a look at our* [*paper*](https://eprint.iacr.org/2025/1434) *for a more detailed description of the IZK TLShare protocol.*

Keep an eye out for part 6, introducing applications of TLShare!

Special thanks to Xiao Wang from Primus Labs for his contributions to TLShare.

## References

1. Oded Regev. 2009. On lattices, learning with errors, random linear codes, and cryptography. J. ACM 56, 6, Article 34 (September 2009), 40 pages. <https://doi.org/10.1145/1568318.1568324>
2. Lyubashevsky, Vadim, Chris Peikert, and Oded Regev. “On ideal lattices and learning with errors over rings.” Annual international conference on the theory and applications of cryptographic techniques. Berlin, Heidelberg: Springer Berlin Heidelberg, 2010.
3. Chillotti, Ilaria, et al. “TFHE: fast fully homomorphic encryption over the torus.” Journal of Cryptology 33.1 (2020): 34–91.
4. Libert, Benoît. “Vector commitments with proofs of smallness: Short range proofs and more.” *IACR International Conference on Public-Key Cryptography*. Cham: Springer Nature Switzerland, 2024.
5. Yang, Kang, et al. “Quicksilver: Efficient and affordable zero-knowledge proofs for circuits and polynomials over any field.” Proceedings of the 2021 ACM SIGSAC Conference on Computer and Communications Security. 2021.

---

[All posts](../../README.md) · [Next → TLShare, Part 6: TLShare Applications](tlshare-6-applications.md)
