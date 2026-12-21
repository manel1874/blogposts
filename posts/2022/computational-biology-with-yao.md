# Privacy-Preserving Computational Biology using Yao protocol

**February 15, 2022** · Medium  
Manuel Batalha dos Santos

[Original on Medium](https://medium.com/@manuel.batalha.santos/privacy-preserving-computational-biology-using-yao-protocol-dbbc2d61bd09) · [Publisher’s RSS feed](https://medium.com/feed/@manuel.batalha.santos)

---

In this story, we elaborate on a topic of computational biology: phylogeny analysis. We digest the algorithm proposed in [this paper](https://ieeexplore.ieee.org/document/9732453) which allows several parties (e.g. genetic companies, laboratories, healthcare institutions) to jointly compute a phylogenetic tree of their genomic sequences without revealing them to anyone. Although the above framework is based on quantum communication technologies, here we stick to a classical-only scenario. We also dive into the implementation details of the system that is present in [this Github repo](https://github.com/manel1874/QSHY).

For a demo of the above implementation assisted with quantum communication technologies check out [this youtube video](https://youtu.be/gPAPgZYbd8E).

## Setup

A common scenario is as follows (Fig. 1). Three entities (Alice, Bob and Charlie) want to study the phylogeny relationship between their genome sequences. However, due to ownership claims, privacy issues or legal barriers, they are not allowed to share their sequences with each other. As we will see, they can leverage Secure Multiparty Computation techniques to overcome this constraint and jointly compute a phylogenetic tree.

![Three parties holding genomic sequences](../../assets/computational-biology-with-yao/01.jpg)

*Fig. 1 — Scenario with three parties (Alice A, Bob B and Charlie C) holding genome sequences.*

## Phylogenetic trees

Very succinctly, phylogenetic trees aim to describe the evolutionary relationship between several groups of organisms by analysing and comparing their genome sequences. The nodes of the tree represent genome sequences and the branches describe mutations between nodes. There are two main categories of algorithms of phylogenetic trees: distance-based methods and character-based methods. In this story, we focus on distance-based algorithms.

The distance-based algorithms used to estimate phylogenetic trees rely on some specific metric between sequences. The choice of this metric depends on the evolutionary model used to describe the substitutions between the sequences. The most common distance-based algorithms are UPGMA, Neighbour-Joining and Fitch-Margoliash. Also, the most common distances are Jukes-Cantor (JC), Kimura 2-parameter (K2P), F84 and LogDet. Here, we will consider the implementation of UPGMA along with Jukes-Cantor distance, i.e. UPGMA+JC.

## UPGMA+JC algorithm

We describe the algorithm along with an example. The JC distance is given by the following formula

![Jukes–Cantor distance](../../assets/computational-biology-with-yao/02.jpg)

The parameter *h* is the Hamming distance between two sequences *x* and *y* and *N* is the size of the sequences. We will abstract the meaning of JC distance in the realm of biology because it is not the purpose of this story to understand its role.

The UPGMA+JC algorithm is divided into two parts:

1. **JC phase:** compute the JC distance between every pair of sequences and save it as a matrix.
2. **UPGMA phase:** based on the distance matrix, group the sequences with the smallest difference and recompute the distance matrix with the new group included. The recomputed distances are given as a mean of the former distances. This process is iterative.

Now, imagine that party A has a set of 6 genome sequences with size 12. In Fig. 2, we show how UPGMA with the Hamming distance flows.

![UPGMA example](../../assets/computational-biology-with-yao/03.gif)

*Fig. 2 — UPGMA with Hamming distance example.*

## Private UPGMA+JC algorithm

The private UPGMA+JC algorithm makes extended use of a particular privacy-preserving protocol named after its creator, Yao. We call our crypto friends Alice and Bob to help us briefly explain the importance of Yao protocol.

Like all Secure Multiparty Computation protocols, the Yao protocol allows two parties, Alice and Bob, to compute some general function *f* without revealing to the other party more than what is implied by the output value of the function *f*. Going back to our use case, the function *f* is the Jukes-Cantor distance between two sequences. Using this Yao protocol, each pair of parties (A, B or C) can compute the distance between their sequences without revealing more than what is implied by the distance value of two sequences.

The private UPGMA+JC algorithm goes as follows:

1. **Private JC phase:**  
   - *Private phase.* Each pair of parties use several instances of the Yao protocol to privately compute the JC distance between their sequences.  
   - *Internal phase.* Each party internally computes the distances between their sequences.  
   - *Share phase. Each party shares with the other parties the distance values the other parties do not have access to.*
2. **UPGMA phase:** Each party computes internally as before.

Again, let us look at an example. Imagine that A, B and C have two, three and one sequences, respectively. Fig. 3 shows how the private algorithm flows.

![Private algorithm](../../assets/computational-biology-with-yao/04.gif)

*Fig. 3 — Private algorithm*

## Implementation details

### Software tools

To implement the above protocol we make use of three different open-source tools:

- [*CBMC-GC compiler*](https://gitlab.com/securityengineering/CBMC-GC-2)*.* This tool is used to generate a boolean circuit representation of the distance function from ANSI-C code.
- [*Libscapi library*](https://github.com/manel1874/libscapi)*.* This library implements important cryptographic primitives for two-party and multi-party protocols. We use the implementation of Yao’s protocol developed in the [MPC-Benchmark](https://github.com/manel1874/MPC-Benchmark) repo.
- [*PHYLIP package*](https://evolution.genetics.washington.edu/phylip.html)*.* This is a C++ open-source project that provides a set of programs to infer phylogenies. We use this package to compute UPGMA distance-based method.

These tools were tested in Ubuntu.16.0.4. We will see in detail how to combine the above tools for the final solution of the private UPGMA+JC.

### Sequences preprocessing

We use 30 SARS-CoV-2 sequences taken from the [GISAID](https://www.gisaid.org/) database. This database collects SARS-CoV-2 genome since the beginning of the pandemic. We then use [Clustal Omega web API](https://www.ebi.ac.uk/Tools/msa/clustalo/) to align the sequences. It outputs sequences in the format given as in Fig. 4.

![Aligned sequence](../../assets/computational-biology-with-yao/05.png)

*Fig. 4 — Sample of an aligned sequence.*

- hCoV-06/Pt: denotes the type of sequence (hCov); sequence number (06) and country origin (Pt — Portugal)
- . . . : deleted sequence for exposition purposes.

After alignment, the real (4-based) sequences were translated to binary sequences according to the following rules: A = 00, C = 01, G = 10 , T = 11. Note that there are special symbols that come from missing elements in the alignment: ‘-’, N, K, W, R. We encode them as 00. So, there will be a bias towards 2-bit block 00. However, we will be able to spot these ‘-’, N, K, W, R elements because they frequently come in blocks of more than 8 letters, i.e. they can be spotted by a sequence of 0’s bigger than sixteen. We use the shell script below (Fig. 5) for the binary translation.

![Sequence encoding](../../assets/computational-biology-with-yao/06.png)

*Fig. 5— Script for sequence binary conversion.*

Note that this alignment procedure is not privacy-preserving and was only used for testing purposes. A privacy-preserving alignment can be easily executed if all parties agree on a public reference sequence and align locally their sequences against this reference.

### Circuit generation (CBMC-GC)

As mentioned, we have to generate a boolean circuit that describes the Jukes-Cantor distance. One way is to write an approximation function of the natural logarithm, however, in this case, there is a better approach. We simply have to note that the function below is a one-to-one function.

![Binary encoding](../../assets/computational-biology-with-yao/07.jpg)

From a privacy point of view, the amount of information given by the hamming weight (hamming distance divided by the length of the string) is the same as the amount of information given by the Jukes-Cantor distance. So, we can privately compute the hamming weight of the sequences and compute the function *f* internally.

Let us see how to generate a circuit description of the hamming weight. Below we show the ANSI-C code used by the CBMC-GC tool (Fig. 6). Next, we break it down and walk you through the generation process.

![Inverted Hamming weight](../../assets/computational-biology-with-yao/08.png)

*Fig. 6 — ANSI-C file for the inverted hamming weight, main.c.*

Our boolean circuit will receive as inputs four-based sequences (A, C, G, T) with size 32 000. Since we are using a boolean circuit representation, the nucleotide sequences must be represented in binary. So, by convention, we use the following 2-bit encoding: A = 00, C = 01, G = 10 and T = 11. This leads to a circuit input size of 64 000 bits. As a result, we start by defining a sequence type of size 4 000 withunsigned short type elements (Fig. 7, lines 1–5). In fact, the type Array_Seq saves 4 000 x 16 = 64 000 bits. Each element of Array_Seq represents a small sequence of eight elements. This is an implementation choice that renders a good compromise between accuracy level and circuit size.

```c
#define LEN_SEQ 4000

typedef struct {
	unsigned short el[LEN_SEQ];
} Array_Seq;
```

The hamming distance between two binary strings *s* and *r* can then be easily computed by XORing them and counting the number of 1’s. This last operation is commonly called popcount. We cannot directly apply this approach because our sequences are in fact four-based sequences. Our popcount function is only interested in computing the number of 2-bit elements that are different between both sequences.

> Example: Let s = AACT and r = ACCA. It is easy to see that the hamming distance between s and r is equal to 2. Now, their boolean representation is

> b(s) = 00 00 01 11

> b(r) = 00 01 01 00

> So, popcout( b(s) xor b(r) ) = popcout(00 01 00 11) = 3

> This discrepancy comes from the binary encoding of T and A, b(T) = 11 and b(A) = 00.

We follow a tailored divide-and-conquer technique. The original technique is described in [this](https://stackoverflow.com/questions/15233121/calculating-hamming-weight-in-o1) stack overflow question or by Henry Warren in his book “[Hacker’s Delight](https://en.wikipedia.org/wiki/Hacker%27s_Delight)”, chapter 5. In summary, the original technique starts by counting in parallel the number of 1’s inside each 2-bit block and saves it in 2-bit blocks. Then, it adds two 2-bit blocks and saves the result in a 4-bit block. It continues until we get the final sum. If we follow directly this approach we might run into wrong results as described in the above example. For our case, instead of counting the number of 1’s inside every 2-bit block, we only care if there is one element 1 inside each 2-bit block. This simply indicates that the elements at that site are different. This is achieved by applying an OR operation (represented by |) to the bits inside each 2-bit block (Fig. 8, line 8). For 4-bit blocks and above we follow the same recipe of the original divide-and-conquer technique.

![Hamming distance](../../assets/computational-biology-with-yao/09.png)

*Fig. 8 — Hamming distance.*

Fig. 9 shows the main function that computes the Hamming weight between two nucleotide sequences INPUT_A and INPUT_B. In fact, it outputs the inverse of the hamming weight: total/distance. Since we know the hamming weight lies between 1 and 0, it renders smaller circuits to use the native integer division operator/ from the CBMC-GC tool and then invert the output after the Yao computation. Otherwise, we would need a fixed precision representation to output decimal numbers.

![Main function](../../assets/computational-biology-with-yao/10.png)

*Fig. 9 — Main function.*

Below we describe the variables used in the mpc_main above:

- INPUT_A and INPUT_B: the binary input sequences of Alice and Bob, respectively. Following the CBMC-GC convention, the input elements must start with the identifierINPUT_.
- OUTPUT_distance: the inverse of the hamming weight. Following the CBMC-GC convention, the output element must start with the identifier OUTPUT_.
- total: keeps track of the number of elements that can be compared between aligned sequences. Since we are working with real aligned sequences, there will be some elements missing in either INPUT_A or INPUT_B sequences. As we saw above, these missing elements are represented by characters ‘-’, N, K, W, R which are encoded as 00. We check if the 16-bit blocks from both sequences are different from the null 16-bit string (Fig. XX lines 10–13) because a sequence of sixteen 0’s is a strong sign that it is a sequence of 8 missing characters (‘-’, N, K, W, R).
- distance: keeps track of the hamming distance between both sequences.
- count_a_xor_b: saves the number of elements that are different in a 16-bit block sequence (i.e. inINPUT_A.el[i]^INPUT_B.el[i] ).

Now, let us see how to use the above main.c file along with CBMC-GC to generate a boolean circuit description. We start with the installation process:

```console
$ git clone https://gitlab.com/securityengineering/CBMC-GC-2.git
$ cd CBMC-GC-2
$ sudo apt-get update
$ sudo apt-get install bison
$ sudo apt-get install flex
$ make minisat2-download
$ make
```

To generate a boolean circuit in the CBMC-GC format you simply run the following command:

```console
$ ~/CBMC-GC-2/bin/cbmc-gc --minimization-time-limit 150 --function mpc_main main.c
```

To generate a file in the Bristol format called mainBristol.txt you run:

```console
$ ~/CBMC-GC-2/bin/circuit-utils --as-bristol mainBristol.txt
```

However, we still have to convert this file into the Scapi format as the Libscapi library does not work with the Bristol format. You can make this translation with the following command from Libscapi:

```console
$ ~/libscapi/tools/circuits/scapiBristolConverter/scapiBristolConverter bristol_to_scapi mainBristol.txt mainScapi.txt 2 true
```

Note, make sure that mainBristol.txt file is inside ~/libscapi/tools/circuits/scapiBristolConverter directory. *Important note*: the converter scapiBristolConverter was manually altered because the output was not tailored to be used with MPC-Benchmark Semi-Honest Yao protocol (only in manel1874/libscapi github fork).

### Yao protocol

We use the MPC-Benchmark implementation of the Yao protocol to privately compute the JC distance between two sequences owned by different parties.

The installation process is as follows. First we have to install some requirements as in [this script](https://github.com/manel1874/QSHY/blob/dev-cq-phylip/install_requirements.sh) [install_requirements.txt](https://github.com/manel1874/QSHY/blob/dev-cq-phylip/install_requirements.sh). Then we install Libscapi library and MPC-Benchmark implementation:

**Libscapi:**

```console
$ cd git clone https://github.com/manel1874/libscapi.git
$ cd libscapi
$ git checkout dev
$ make
```

**MPC-Benchmark:**

```console
$ git clone https://github.com/manel1874/MPC-Benchmark
$ cd MPC-Benchmark
$ git checkout dev
$ cd SemiHonestYao
$ cmake . && make
```

Now, we use MPC-Benchmark program SemiHonestYao to compute the JC privately as follows. First, we need to provide the tool with the following files:

- **Input file** (e.g. Inputsi.txt ): each party *i* (0 for Alice and 1 for Bob) must have their own input file with the same number of input bits as the boolean circuit. In our case, this corresponds to the boolean encoding of the sequences described above.
- **Communication file** (e.g. Parties): some file with the IP/port specification.

```ini
party_0_ip = 127.0.0.1
party_1_ip = 127.0.0.1
party_0_port = 8000
party_1_port = 8020
```

- **Config file** (e.g. YaoConfig.txt): configuration file that tells the program the name and directory location of both the inputs (input_file_party_i) and the boolean circuit description (circuit_file).

```ini
print_output = true
input_section = HW
circuit_type = NoFixedKey
```

```ini
[HW-Linux]
circuit_file = some/directory/to/mainScapi.txt
input_file_party_1 = some/directory/to/Inputs0.txt
input_file_party_2 = some/directory/to/Inputs1.txt
```

In order to run the Yao Protocol for party *i* run the following command:

```console
$ ./SemiHonestYao -partyID i -configFile YaoConfig.txt 
-partiesFile Parties -internalIterationsNumber 1
```

Regarding our UPGMA+JC algorithm, each pair of entities (company, laboratory and university) run the above command for each of their sequences, internally invert and compute the function from Fig. XX.

### PHYLIP

After computing the distance matrix, each party can internally use the PHYLIP package program to compute the phylogenetic tree using the UPGMA algorithm. Note that the distance matrix should be saved inside the folderphylip-3.697/exe under the name infile and should be structured as described [here](https://mothur.org/wiki/phylip-formatted_distance_matrix/). Also, run ./neighbor and choose the UPGMA option.

We can use subprocess package from python to automate this process as shown in Fig. 10.

![PHYLIP automation](../../assets/computational-biology-with-yao/11.png)

*Fig. 10 — PHYLIP automation with python.*

---

[All posts](../../README.md)
