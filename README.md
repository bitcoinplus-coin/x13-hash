![X13 hash library for Bitcoin Plus](assets/bitcoin-plus-desktop-wallet-staking-xbc-app-banner.png)

# X13 Hash Library for Bitcoin Plus

This repository holds the C hash library for the X13 algorithm used by Bitcoin Plus. The downloads below are the companion Bitcoin Plus desktop app.

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


> X13 chains thirteen hash functions, and this library runs the whole chain in one call.

## What this repository does

This repository holds the C implementation of the X13 hash algorithm for Bitcoin Plus. X13 is a chained hash: the input goes through thirteen hash functions in a fixed order, and the digest from each step becomes the input of the next. One call to the library runs the whole chain and returns the final 256-bit result. Bitcoin Plus uses X13 as the proof-of-work hash of its network, which is why the algorithm has its own repository.

The chain uses the functions blake, bmw, cubehash, echo, fugue, groestl, hamsi, jh, keccak, luffa, shavite, simd and skein. Each one sits in its own folder under the sha3 directory with its own source files and sph headers. The library wraps those stages in a small module: x13.c and x13.h hold the public interface, and x13module.c connects the module to a Python build. setup.py builds the module, and test.py runs the test vectors against it.

Because every stage takes a 256-bit value and returns a 256-bit value, the chain is easy to test one link at a time. A developer can run the full chain through the public call, then run single stages from the sha3 sources and compare the intermediate digests. The sph headers give all thirteen stages the same calling pattern, so the code around them stays short.

Because the chain runs in plain C, the same code is easy to read and easy to embed. It carries no wallet keys, no network code and no coin state: it takes bytes and returns bytes, which makes it a useful reference for anyone who wants to check how X13 behaves on a given input. The library has no threads and no global state to manage, so a program can call it from any context that owns the input buffer.

## Who uses it

Developers who work on X13 hashing use this repository as a compact reference: each stage is isolated, so a change to one function can be tested without touching the rest. Miners and mining-pool operators use the same chain in their own software, and they compare results with this library when they check an implementation.

Node builders and wallet developers use it to confirm that a block hash matches the rest of the network. Learners use it too: the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-mining.md">guide to mining XBC and the X13 algorithm</a> explains how the hash fits into block production, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">plain-language guide to what XBC is</a> puts it in context.

## Setup

The repository carries a Python setup file, so the module builds with the standard Python build command.

1. Get the source code from the default branch of this repository.
2. Make sure a C compiler and Python are installed on your machine.
3. Run `python setup.py build` to compile the C sources into the module.
4. Run `python test.py` to check the module against the test vectors.
5. Call the X13 functions from your own code through the interface in x13.h.

A test run that passes shows that all thirteen stages match the expected vectors. If a stage fails, its folder under sha3 has the source to compare against. To embed the library in a C program, include x13.h and compile x13.c together with the stage sources from the sha3 folders.

The desktop wallet and node tools that use this algorithm come from the companion <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet">Bitcoin Plus desktop wallet repository</a>, and the install section above covers that app.

## Contents

| Path | Purpose |
| --- | --- |
| `x13.c` | X13 chain implementation that runs the thirteen stages in order |
| `x13.h` | Public header for the X13 interface |
| `x13module.c` | Module wrapper that exposes the library to the Python build |
| `setup.py` | Python build file for the module |
| `test.py` | Test script with X13 test vectors |
| `sha3/` | The thirteen hash stages and their sph headers |

The sha3 directory holds the source of each stage: blake, bmw, cubehash, echo, fugue, groestl, hamsi, jh, keccak, luffa, shavite, simd and skein, plus the sph headers that describe the shared interface of the stages. Each stage folder follows the same layout, so reading one stage shows you how the other twelve work.

## Documentation and license

The X13 library is the hashing tool of the same account that publishes the Bitcoin Plus desktop wallet. For how the algorithm fits into the coin, read the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-mining.md">mining and X13 guide</a> and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-whitepaper.md">Bitcoin Plus whitepaper and design history</a>. For the state of the source code and the release cycle, read the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md">project status guide</a>.

The source is open under the MIT license, the same license as the Bitcoin Plus desktop wallet. The download table at the top of this page installs the companion desktop app; the hash library source stays in this repository.
