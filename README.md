# EVM ABI Decoder

[![License](https://img.shields.io/github/license/osslabz/evm-abi-decoder)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/osslabz/evm-abi-decoder/build-on-push.yml?branch=dev&label=build&logo=git)](https://github.com/osslabz/evm-abi-decoder/actions/workflows/build-on-push.yml)
[![Release](https://img.shields.io/github/actions/workflow/status/osslabz/evm-abi-decoder/release.yml?branch=dev&label=release&logo=semanticrelease)](https://github.com/osslabz/evm-abi-decoder/actions/workflows/release.yml)
[![Reproducible Builds](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/jvm-repo-rebuild/reproducible-central/master/content/net/osslabz/evm-abi-decode/badge.json)](https://github.com/jvm-repo-rebuild/reproducible-central/blob/master/content/net/osslabz/evm-abi-decode/README.md)
[![Maven Central](https://img.shields.io/maven-central/v/net.osslabz/evm-abi-decoder?label=Maven%20Central)](https://central.sonatype.com/artifact/net.osslabz/evm-abi-decoder)

Decoder for raw EVM transaction input and log events, driven by the contract's JSON ABI. It works for Ethereum and
compatible chains such as Avalanche or BSC. The API is 0.x and can still change.

The code is based on [Bryce Neal's](https://github.com/prettymuchbryce) project
[abidecoder](https://github.com/prettymuchbryce/abidecoder) (Kotlin), which is a port of
[ConsenSys](https://github.com/ConsenSys) [abi-decoder](https://github.com/ConsenSys/abi-decoder) (JavaScript). The
original is written in Kotlin, depends on the deprecated [ethereumj](https://github.com/ethereum/ethereumj) and is not
on Maven Central. This is a rewrite in Java. It derives from abidecoder (GPL) and ethereumj (LGPL).

## Installation

Requires Java 8 or later.

```xml
<dependency>
    <groupId>net.osslabz</groupId>
    <artifactId>evm-abi-decoder</artifactId>
    <version>0.1.9</version>
</dependency>
```

### Snapshots

Every push to `dev` publishes the next version as a `-SNAPSHOT` to Central's snapshot repository. Maven doesn't
search that repository by default, so a build that wants a snapshot declares it:

```xml
<repositories>
    <repository>
        <id>central-snapshots</id>
        <url>https://central.sonatype.com/repository/maven-snapshots/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```

## Usage

Loads the UniswapV2Router02 contract and parses a swap transaction:

```java
// Abi can be found here: https://etherscan.io/address/0x7a250d5630b4cf539739df2c5dacb4c659f2488d#code
AbiDecoder uniswapv2Abi = new AbiDecoder(this.getClass().getResource("/abiFiles/UniswapV2Router02.json").getFile());

// tx: https://etherscan.io/tx/0xde2b61c91842494ac208e25a2a64d99997c382f6aaf0719d6a719b5cff1f8a07
String inputData = "0x18cbafe5000000000000000000000000000000000000000000000000000000000098968000000000000000000000000000000000000000000000000000165284993ac4ac00000000000000000000000000000000000000000000000000000000000000a0000000000000000000000000d4cf8e47beac55b42ae58991785fa326d9384bd10000000000000000000000000000000000000000000000000000000062e8d8510000000000000000000000000000000000000000000000000000000000000002000000000000000000000000a0b86991c6218b36c1d19d4a2e9eb0ce3606eb48000000000000000000000000c02aaa39b223fe8d0a0e5c4f27ead9083c756cc2";

/**
 * #  Name          Type       Data
 * ----------------------------------------------------------------------
 * 0  amountIn      uint256    10000000
 * 1  amountOutMin  uint256    6283178947560620
 * 2  path          address[]  0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48
 *                             0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2
 * 3  to            address    0xD4CF8e47BeAC55b42Ae58991785Fa326d9384Bd1
 * 4  deadline      uint256    1659426897
 */

DecodedFunctionCall decodedFunctionCall = uniswapv2Abi.decodeFunctionCall(inputData);

System.out.println(decodedFunctionCall.getName()); // prints swapExactTokensForETH
```

Log events decode the same way. Pass the log's topics and data to `decodeLogEvent`:

```java
DecodedFunctionCall event = uniswapv2Abi.decodeLogEvent(topics, data);
```

## Logging

The library logs through slf4j-api and ships no binding. The application adds one.

## License

GNU General Public License v3.0, see [LICENSE](LICENSE).
