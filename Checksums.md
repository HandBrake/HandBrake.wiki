This page mirrors the checksums for official HandBrake downloads on https://handbrake.fr. Checksums should always match those listed on https://handbrake.fr/checksums.php. If there is a discrepancy, please make us aware by raising an [Issue](https://github.com/HandBrake/HandBrake/issues).

## Where to Download HandBrake

The only official download site for HandBrake is our main website: https://handbrake.fr/downloads.php 

We recommend you verify the hashes for any files you download match those listed here, *especially* if you choose to download from a third-party site.

## Validating checksums

**If the hashes for any files do not match those listed here and on our website, the files may be corrupt or tampered with. You should delete any files with non-matching hashes, then download from https://handbrake.fr/downloads.php and verify again.**

### macOS and Linux Users

The following instructions have been tested on macOS and Ubuntu Linux, and assume you have downloaded the files to the `Downloads` folder in your home directory.

Open a terminal (`/Applications/Utilities/Terminal.app` on macOS) and run the following commands:

```
cd ~/Downloads
shasum -a 256 HandBrake-*
```

The SHA256 for each file will be printed.

### Windows Users
Open up the Windows Command Prompt and run the command:
```
cd Downloads
certUtil -hashfile <filename> SHA256
```
Replacing the filename with the specific filename you wish to find the hash for.


## Current Release

### Version (1.12.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.12.0-arm64-Win_GUI.exe | 18.9 | 9debfe988de1818d2053079007e9c13f8875379f07b5abf27942d11195b8de73 |
| HandBrake-1.12.0-arm64-Win_GUI.zip | 27.62 | 8fe6040bb48d8da5deba1fa6dff1a5d34cec6164c60201c069bad6ab96784826 |
| HandBrake-1.12.0-source.tar.bz2 | 11.29 | 333af0e30046b5e1e1d5cdd81973f1fdb2a76a2265a85590d5cc74126369bd21 |
| HandBrake-1.12.0-x86_64-Win_GUI.exe | 25.55 | 11935f48c0b8414c8ff944e3e24e19783980493522a0853f70e44f2e8bfdca67 |
| HandBrake-1.12.0-x86_64-Win_GUI.zip | 35.18 | 435b2ade519e2229fc1cc2268c8440578b4324d7d1a9ab3caf29749719a95c9f |
| HandBrake-1.12.0-x86_64.flatpak | 31.63 | 8d3e562526c93a5cecb099a6cde0afacc74ce36264cb4b0ac9365842adcd691b |
| HandBrake-1.12.0.dmg | 48.79 | 8d3de56b9a72146bb1804e53af56a97816509f98f478a520e8ea15499ed31309 |
| HandBrake.Plugin.IntelMediaSDK-1.12.0-x86_64.flatpak | 13.64 | 3a17f921f585f9c02d55ca0016ab4d2a70030e237164697dc846bcc2905208f5 |
| HandBrakeCLI-1.12.0-win-aarch64.zip | 19.5 | 9984145a51a5b6d3454764addbd8b519f75b4430d3e37a89e4c73cafd2f58838 |
| HandBrakeCLI-1.12.0-win-x86_64.zip | 26 | 1b2e6b7dbd78e434d681a5171f779358ea0b4b73392fc182804c146bd37af4b7 |
| HandBrakeCLI-1.12.0.dmg | 37.99 | bc0a8722a1af428f85c3708f28454f3e9cf3b650a525894aa5a9e86403fd2dd5 |
| LibHB-1.12.0-win-aarch64.zip | 19.76 | 9fa7f4ed0f9afb824e69f10af44623e6702d4f4b9e022fd42a2a5bce2a46e382 |
| LibHB-1.12.0-win-x86_64.zip | 26.42 | b14e948590d1bbf7bffcdeaf8782d2e12205608e79a9b9328acf55f4143d7f3b |

## Previous Releases

### Version (1.11.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.11.2-arm64-Win_GUI.exe | 17.73 | fb69bafceb4e0ec208e3a7ea08eb1d119c49eb42e9954ad665cc75aa94d020b8 |
| HandBrake-1.11.2-arm64-Win_GUI.zip | 26.15 | b5a9618de5c38b95a4e9161e8f5a20a06fbc1d1fefff6d65cc47438ba6d6a36a |
| HandBrake-1.11.2-source.tar.bz2 | 11.22 | 12b046350f2422dc28783ff94229aff4ba5fe5e683431e057355d36163b2593a |
| HandBrake-1.11.2-x86_64-Win_GUI.exe | 24.16 | 6becb8e5a041941d5f2fd6fe83c66fc15b2b16190e2e79f5ad47eb4cd18df8cd |
| HandBrake-1.11.2-x86_64-Win_GUI.zip | 33.32 | a8b9e38b085da2ed7309868bdf8b49a900453946d25d58612071957f21eebd27 |
| HandBrake-1.11.2-x86_64.flatpak | 28.39 | 8383defa3a845b77e6589bebe9c346921747a5c33b4de7b90eddd2ba863a52e5 |
| HandBrake-1.11.2.dmg | 45.76 | 4afe27aaa77a7bbb0dcda1a335d96a5f53649f2649fb84de6982ffecc35de9d7 |
| HandBrake.Plugin.IntelMediaSDK-1.11.2-x86_64.flatpak | 12.63 | cbe9be38cecbd09dd77d92f3b00b5c8798ab69fdd6e368a3d5c69ba82fc30dc4 |
| HandBrakeCLI-1.11.2-win-aarch64.zip | 18.42 | 708ac040bf1ca41d46dbe5f355b588863d60366a67072a974e6829c314ac060d |
| HandBrakeCLI-1.11.2-win-x86_64.zip | 24.53 | 80bfe8d5f5d11cc3ef76b834add3ed4e82dee6523ffeb435c283f88b1a21f09d |
| HandBrakeCLI-1.11.2.dmg | 36.42 | 14463aa81038aaa3ce421dc6cee65fd6c82fdabda040931541ccca38939299fa |
| LibHB-1.11.2-win-aarch64.zip | 18.71 | 20770e521765b03a93533b5a44f4b97c5d66eeb600f9037f83890596ea7e3ceb |
| LibHB-1.11.2-win-x86_64.zip | 24.99 | d9bd679822f2c313f4918e7833eb2f57a9d2ceeb7ed0152343bc99c9cb44bdb0 |

### Version (1.11.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.11.1-arm64-Win_GUI.exe | 17.71 | d12a827ba02580ace710cf053d55e0602d4e8cbc2a490a18505ce378a368ac07 |
| HandBrake-1.11.1-arm64-Win_GUI.zip | 26.13 | 7ebfa01c686db5df3ce75d92f8d1bdb2f1e65fa3358a7c6133fb8d46230de7b0 |
| HandBrake-1.11.1-source.tar.bz2 | 11.21 | 4ff6a8a57c9b1cea51025306e313eee423b0fa1a8b7799aeaa8d4d7c457a7310 |
| HandBrake-1.11.1-x86_64-Win_GUI.exe | 24.13 | 19e3817012df1fd006ed9f56ec6db33048bf72a792272dab34765c33d9c85344 |
| HandBrake-1.11.1-x86_64-Win_GUI.zip | 33.31 | 2755446dd27a5276bbf6f32e78af44dba0c36a0d801e00bf2f4374fd21e2f5a7 |
| HandBrake-1.11.1-x86_64.flatpak | 28.36 | eafa1c5b0477015318a9f8083fdc502cf2382a7d50cd3e4fd845e8cec91a229f |
| HandBrake-1.11.1.dmg | 45.51 | 0973dcc4ccf53388498fbb35dbf7118b28276f2fe4ecbf08eca8596985f2c684 |
| HandBrake.Plugin.IntelMediaSDK-1.11.1-x86_64.flatpak | 12.63 | 221f20b23ecf56984fb4da41cb0b97fff06d396ca35b286c8eb09de4b1c9f6b1 |
| HandBrakeCLI-1.11.1-win-aarch64.zip | 18.41 | 0d55e25f011e661733f0bbf9405f5859b3950cbbfeac63439cf7298517aede2c |
| HandBrakeCLI-1.11.1-win-x86_64.zip | 24.52 | 83f7600fb14375d1a6cb96c37d9ee20a2832afe4ce1d5453a490e08ff5859863 |
| HandBrakeCLI-1.11.1.dmg | 36.3 | 1fb6a6ddb386c022b42c440a7b841ea678f0997f3a64211c92bfc3cd78b4fbab |
| LibHB-1.11.1-win-aarch64.zip | 18.69 | 3fd664f7230d2b1b33464795524d284b4bde958d26dce44a4fbc4f73bbe56c8d |
| LibHB-1.11.1-win-x86_64.zip | 24.98 | 40441151746af458c18562b062e9241a68490c8cb22a68746309be70291fda00 |

### Version (1.11.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.11.0-arm64-Win_GUI.exe | 17.71 | 41cca794716a8a05a12d748ad7c6d16fa0ba3c7c83ea1919822c422ee9685249 |
| HandBrake-1.11.0-arm64-Win_GUI.zip | 26.13 | 750d8fec962150e89bc4b438c4e927c0a4fce1c28c71b3f1410cff2aeeb063db |
| HandBrake-1.11.0-source.tar.bz2 | 11.21 | c5de77365b083f519c76b9edcc0685d8bda9ce04fc0ad59c3c38145355ef1b17 |
| HandBrake-1.11.0-x86_64-Win_GUI.exe | 24.11 | ca41b35f173dd161f5d5ce0bad6c9f989c00e5a2653b14c913884cfbeb2f00d5 |
| HandBrake-1.11.0-x86_64-Win_GUI.zip | 33.3 | a3fcfa5ea781f062a4288552a243f26ceeada087cdc1cd60d8891abdbb5991e8 |
| HandBrake-1.11.0-x86_64.flatpak | 28.36 | 4547670392f52a1f7b6521819a3b104133c25f58aa82201a433544820223cf71 |
| HandBrake-1.11.0.dmg | 46.87 | d63d9bb325b8d5b5469b56b534422b6437f015baf6fce9d4323a1e55ded5c365 |
| HandBrake.Plugin.IntelMediaSDK-1.11.0-x86_64.flatpak | 12.63 | 7b29ceefbe6087222048ab03d7c41b7f52961afcb5829a1259bc0ccd6418fc2f |
| HandBrakeCLI-1.11.0-win-aarch64.zip | 18.41 | 2f0374f1cf085be341ac49c2daa9b8c3f31ba1d8c824e1877589b39044332f9f |
| HandBrakeCLI-1.11.0-win-x86_64.zip | 24.52 | dd3486717ca417b54746e2ccedeaaba2fd982d0236261c4529b4d7d788adc593 |
| HandBrakeCLI-1.11.0.dmg | 36.32 | 0bbae8b274ff4ea30b9c3acf3db57d76bb6157e4aff762f576e7c2909c78be05 |
| LibHB-1.11.0-win-aarch64.zip | 18.69 | 41135eb56f5001659003c7bcbbbe7e0a29b1a13eafc51c53601e6131452796ab |
| LibHB-1.11.0-win-x86_64.zip | 24.98 | e12d2d42e39657d20529289059edddd01c16532b46c0d452e67f25c50a453ffa |

### Version (1.10.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.10.2-arm64-Win_GUI.exe | 17.41 | d1edb0bb61a725b1919bf2d0f17dad3de7b78b175cf3196b2b320eb3f50a07c3 |
| HandBrake-1.10.2-arm64-Win_GUI.zip | 25.87 | 478c192deecb70353c39e9e7d0b196624ed9316ed275eead4871b5c353a305b3 |
| HandBrake-1.10.2-source.tar.bz2 | 9.04 | c65e1cc4f8cfc36c24107b92c28d60e71ef185ec983e9a5841facffafea5f8db |
| HandBrake-1.10.2-x86_64-Win_GUI.exe | 23.18 | ff868bb43c19a4fd8bec8f4b9d83a756f6818cf4b229012715f35eb2416673cd |
| HandBrake-1.10.2-x86_64-Win_GUI.zip | 31.92 | 5a64cead359cbc39f453f61f3a2c35748872690d4c3cc9f22b7c04bd8dda625d |
| HandBrake-1.10.2-x86_64.flatpak | 25.52 | 5001f28e4e301049a4cf17b100f067ae97e5d952111cd60c596a3140585f7afd |
| HandBrake-1.10.2.dmg | 41.63 | 32a7771d89f02d5d80d5a45711620fb206b22e7182acd8375d1d87afed7b4fd3 |
| HandBrake.Plugin.IntelMediaSDK-1.10.2-x86_64.flatpak | 12.57 | 2ea5ae8cd819c1b1292606de16ae083ca84706e4494d7652b6ef5041351b885c |
| HandBrakeCLI-1.10.2-win-aarch64.zip | 17.31 | a4709c5a64b9f1cfeb5aa271d8081699b325e363e367b9619ef3449a33c9885b |
| HandBrakeCLI-1.10.2-win-x86_64.zip | 21.62 | f0fc3b1c3c4b7a24618417ff6a1f50e2158ad9dab68717f7997c2ea3a5895004 |
| HandBrakeCLI-1.10.2.dmg | 35.49 | dbe677063949905b3efdc83c6e40da28d369f80b313bf89a990ae6544be57934 |
| LibHB-1.10.2-win-aarch64.zip | 17.57 | 2d8889077a1677ed2c1270d10eef0ac696f3e724d5a39f5925479ab7cb9ab269 |
| LibHB-1.10.2-win-x86_64.zip | 22.1 | 01abfaf6d8e954a3347af357ce9c21867415316dafb31787c69f2bf9ab23d6ba |

### Version (1.10.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.10.1-arm64-Win_GUI.exe | 17.39 | e4c40458ec06c5d144613f9741b7a7fb3612edd75e58b3b0c898431993f8a73d |
| HandBrake-1.10.1-arm64-Win_GUI.zip | 25.87 | dce91a9d6af54a34b8108a7e786a2ab66b779a462196de47a6ab2b495d43a647 |
| HandBrake-1.10.1-source.tar.bz2 | 9.05 | eafa87d64b99c457240675f6b89a7f6aa3c1eb56352ec057a0a0949ba449fe8e |
| HandBrake-1.10.1-x86_64-Win_GUI.exe | 23.19 | 371e5a2c242d8cfed85882bc2e092c020c808e86085a55a6adcab7ef5eaf3a46 |
| HandBrake-1.10.1-x86_64-Win_GUI.zip | 31.92 | bbe039514880afeffb90c425dce0ab7f24bb4c0f3159efb069767c5ffc3bcbdc |
| HandBrake-1.10.1-x86_64.flatpak | 25.52 | a138671b1555a4fda042696080c758c2097f45dc9b08a41334b120ad9b9eeddc |
| HandBrake-1.10.1.dmg | 41.62 | bf04b330d7773bec47886cc16c0c5bdfefcfd7edcb83955eaae0aac2679a7883 |
| HandBrake.Plugin.IntelMediaSDK-1.10.1-x86_64.flatpak | 12.57 | 8661b6788b771d30376a4b7c2f5d52f4201e515ca53e83e329862676811cf63e |
| HandBrakeCLI-1.10.1-win-aarch64.zip | 17.31 | 2dea60704cac7d8be9ebfb558c906d0160c58e4af2c96b28298820bd4b163555 |
| HandBrakeCLI-1.10.1-win-x86_64.zip | 21.62 | 3cc486d0cf388c953aa11c7a178eb01ea25baa2538f08a187e4b5f6d1439c6bf |
| HandBrakeCLI-1.10.1.dmg | 35.49 | 7073eba0bb13e6eaaf2308fec165f817f758ca944c85a3b2c9ac6fcf9a914d64 |
| LibHB-1.10.1-win-aarch64.zip | 17.57 | 6efa6a07a1fd400f3ed0737ccf7968503ee0425d2d853a88eb2a7bd37deac8f5 |
| LibHB-1.10.1-win-x86_64.zip | 22.11 | cf47a95ef61104bae81e563240841d40f9328cd572bcd6e62c38c58f4841dbad |

### Version (1.10.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.10.0-arm64-Win_GUI.exe | 17.36 | 9b269f9f6ef5405edad17159a5cc83d6954fcb3550fe7d0dbac6fd872c311dcd |
| HandBrake-1.10.0-arm64-Win_GUI.zip | 25.84 | 8e4cf9c1b45cd1532188916622cde310b1b17197f2efb35e8a8b5dbb117564ee |
| HandBrake-1.10.0-source.tar.bz2 | 9.01 | f931012ee251113d996b61aceaaef57165efcc5ea5a2705efffc4265f6b53d26 |
| HandBrake-1.10.0-x86_64-Win_GUI.exe | 23.18 | 6996b406cc4a15fa9754cf04704a6a230034a74c727f2419f3976b39a5552f93 |
| HandBrake-1.10.0-x86_64-Win_GUI.zip | 31.9 | fedd215447e6ae35edca9db2246b7263492183da66f2d401c87faae94b8a2617 |
| HandBrake-1.10.0-x86_64.flatpak | 25.52 | c3c29cc2ba16d3c5b7bf16a46f298327bbf77aaf79dd97f762935989613c264e |
| HandBrake-1.10.0.dmg | 41.6 | b74b347a97c8077eccc20182c5f910fe692a49765e2aadc3a5cdde262a2ea2c1 |
| HandBrake.Plugin.IntelMediaSDK-1.10.0-x86_64.flatpak | 12.57 | bb1d4d6cbbdffe68683abd15873f421bbf471882a493889f8cbb8917e0d9f881 |
| HandBrakeCLI-1.10.0-win-aarch64.zip | 17.31 | 097dc47184b793d619885b1f146d19b9c22f467dc65f3022dbf9207c97f8c394 |
| HandBrakeCLI-1.10.0-win-x86_64.zip | 21.61 | 9c80e017cc98b7c473d0bacb208c625f03661dbeba41e1683942e2a161ae21e6 |
| HandBrakeCLI-1.10.0.dmg | 35.48 | 66d2e3322de7af115a1207bb687f4422115c71da2f277db0917cd0f172b7cdd5 |
| LibHB-1.10.0-win-aarch64.zip | 17.56 | abba4c0cce6ab6b697df77781ad78984137a07c756101f987ecd40e85fa1ed87 |
| LibHB-1.10.0-win-x86_64.zip | 22.1 | ec0956a14075f85120ae3887caffbc310d1e3c5b45ceaf834c539f932a826b2d |

### Version (1.9.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.9.2-arm64-Win_GUI.exe | 16.81 | d508eecebb0a856b6070fae836172f87120ccd308278653cb9fb5d898d5dd574 |
| HandBrake-1.9.2-arm64-Win_GUI.zip | 24.9 | d3c935afe4d0c14aef0b08d76ee236a5a79a6ac17fa5f47d6cd6b9688da1c4e4 |
| HandBrake-1.9.2-source.tar.bz2 | 8.99 | f56696b9863a6c926c0eabdcb980cece9aa222c650278d455ac6873d3220ce49 |
| HandBrake-1.9.2-x86_64-Win_GUI.exe | 23.15 | 9f8e649d9ec9ddf532ef82e2fb9f32ff0009ae2f8c124bcabfb0846dff9f585c |
| HandBrake-1.9.2-x86_64-Win_GUI.zip | 31.82 | 885a13687fbc7e3b3c4e8858b13e089a2a22d2b9c2faa2875da2d21511c6071d |
| HandBrake-1.9.2-x86_64.flatpak | 24.79 | 4afb9769fd5dc45e79e515932eacc887354d0622c6abf90d7bc2ecb845d078ad |
| HandBrake-1.9.2.dmg | 40.38 | 61a57c53311a0ca23e58367f512134af99428c14ac3a62665f245fc5e46c3791 |
| HandBrake.Plugin.IntelMediaSDK-1.9.2-x86_64.flatpak | 12.13 | 72877efd376b63da12348083697eab53f3782a1964c70fd9b286a32704cd7475 |
| HandBrakeCLI-1.9.2-win-aarch64.zip | 16.38 | c82632f01ca021c06da473266f43c9d35e8b118aca0ecec03ef1f9c0408b0d9c |
| HandBrakeCLI-1.9.2-win-x86_64.zip | 21.68 | cc875eda177a4105b99664136719c893db989a4456c4d3a9fc9e8d8742018413 |
| HandBrakeCLI-1.9.2-x86_64.flatpak | 11.85 | 2e2006766ad3f88c7087f377f12cd0e5650b556f530e8074519bb2ada31a400b |
| HandBrakeCLI-1.9.2.dmg | 34.38 | d38beb1b503e0fe75774a1eb0b819b0729e9dc7464fbbce439993fbf95921cf3 |
| LibHB-1.9.2-win-aarch64.zip | 16.65 | e66f8e1578539f5d8409e695cf3208953ccc7ae1696f5ddc145b2f191e34a032 |
| LibHB-1.9.2-win-x86_64.zip | 22.16 | 44886b7391349ca0e1e3b9077b06426807fe30c84e2cd74506d5fe69112c5b8e |

### Version (1.9.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.9.1-arm64-Win_GUI.exe | 16.81 | c3361a62e865797d71d98eba4c33fbf97cae4943dc24c97f3affd38609dab907 |
| HandBrake-1.9.1-arm64-Win_GUI.zip | 24.89 | 8c545febc4a10e3440fce88bbf9330bbc0491fd8230b558f1216490ff1288884 |
| HandBrake-1.9.1-source.tar.bz2 | 8.99 | d7678a38664f00f2fe03679b15f70ecca15a44da858aa04c0fcf1d20266fe694 |
| HandBrake-1.9.1-x86_64-Win_GUI.exe | 23.12 | 9bdb3c527d63d9b0382c23925b548cf729b2d2805d449d6cfe6be81bae0ca1a9 |
| HandBrake-1.9.1-x86_64-Win_GUI.zip | 31.82 | a768b73ac6faf9c921f47fc7d2acbef386ceece4bfbc261af2a5fb3b8796e859 |
| HandBrake-1.9.1-x86_64.flatpak | 24.81 | ef4ecd652972b28e7626b2a92a352d4f9348b5bfaa98ff80c870ddf3b89e149b |
| HandBrake-1.9.1.dmg | 40.38 | b8562df7b00afd949d2070eb4f9113cf9232f1ed40812e75ecc3413ab1955d19 |
| HandBrake.Plugin.IntelMediaSDK-1.9.1-x86_64.flatpak | 12.13 | 5c3743b9399864e0b4b4d7abc3a8b51bd7cb97040d240398b456066b3b7af575 |
| HandBrakeCLI-1.9.1-win-aarch64.zip | 16.38 | d9b2fe1167d2df8907b6309e0282e37ca20ae27032bcfaac7d8ff4b551ae1c95 |
| HandBrakeCLI-1.9.1-win-x86_64.zip | 21.68 | b744e2a077c8cf1cd9905ea6be0f7080208e74aba81e4930a12d8c013c1440fe |
| HandBrakeCLI-1.9.1.dmg | 34.38 | 94f7271786f37590e4c84fa0d9672823be1dcd88e7fd3990f4f83d73027fc3ac |

### Version (1.9.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.9.0-arm64-Win_GUI.exe | 16.8 | 61a8bc82bb4b03052277d78522bc23652e61fcd5fa467d08cd16bda2d2fe01f2 |
| HandBrake-1.9.0-arm64-Win_GUI.zip | 24.89 | cadd2c2dc00b702bd30537948be093c34b64e4b91766ce1438a76b8c83e9f779 |
| HandBrake-1.9.0-source.tar.bz2 | 8.99 | c15b451502f5c938798595df897a41290e8881b3efb8edd69ff7db2d985733b0 |
| HandBrake-1.9.0-x86_64-Win_GUI.exe | 23.12 | f2ca6408b3db51ab441ca8652d54c31aac0cf50804c12d5b406e04fef740b3ef |
| HandBrake-1.9.0-x86_64-Win_GUI.zip | 31.8 | 889fb14bae568541db07982bcad2bb85db3c72f8397a2d010a0c437c80f577f0 |
| HandBrake-1.9.0-x86_64.flatpak | 24.77 | 6477d205a8c3cdd44585f0bae34f8e665e025f76c943be81805211111b42c8a5 |
| HandBrake-1.9.0.dmg | 40.34 | 91478482165890fd1191aaccd8970dd871b0975e728b73ea3ac4025d821a4193 |
| HandBrake.Plugin.IntelMediaSDK-1.9.0-x86_64.flatpak | 12.13 | 3f3063393a13c1cbcc095c444d1fa69c5901d0bddecd94338ee9abf7843d0c4f |
| HandBrakeCLI-1.9.0-win-aarch64.zip | 16.39 | 60fb40cbcb7bdf286331b1a16adeda956de609f146361aaa0d6c05957cf1ab0b |
| HandBrakeCLI-1.9.0-win-x86_64.zip | 21.67 | cf08efa3f63e14e0687d112b5793805f8bdfea73cdd1e36723817f021ff9b674 |
| HandBrakeCLI-1.9.0-x86_64.flatpak | 11.84 | a87b54b1fcde4dd87fc32777c2dc7b24aa179f12d44d08a349f91e7bc3281fda |
| HandBrakeCLI-1.9.0.dmg | 34.37 | a523d9bec4debc8cdbc7977ea49fe0b1d12063e3e2144888aff968e88fb5accb |

### Version (1.8.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.8.2-arm64-Win_GUI.exe | 16.42 | bf27e271cde31e96fb28df7951e25abefe97494eaacaf586d0612de7ee50116a |
| HandBrake-1.8.2-arm64-Win_GUI.zip | 24.38 | 612f34462d91d0bc7b5a24675b448d85b52680d55abef59321b2f8c88e5ae575 |
| HandBrake-1.8.2-source.tar.bz2 | 8.97 | aba13abb550cc57847010b1a6bdf2c2cf76f5fcdf97616fa184b7f4639f5541b |
| HandBrake-1.8.2-x86_64-Win_GUI.exe | 22.68 | e4c3c965ed05492f73fa261d2e2560ed9f0506474956eefab176c44ee709a1ab |
| HandBrake-1.8.2-x86_64-Win_GUI.zip | 31.47 | 9cc3b545ec35c5a882e02a3f5e54d634eda7e8ab73f69c436b608dafaf883c5c |
| HandBrake-1.8.2-x86_64.flatpak | 23.94 | c92e9e5384a45882a624ea038ab10d246736529d57c729abcdc9f4958e5d0c36 |
| HandBrake-1.8.2.dmg | 39.47 | a59dc16b6aa6ce5041672620b3eebe2e51bb3205e4bd0a562359cbf1323b2d84 |
| HandBrake.Plugin.IntelMediaSDK-1.8.2-x86_64.flatpak | 11.84 | 613c2a1d82f7f5c35b1dcdceaccea73d36fb416bd92572346e90bbeca4ed8ee3 |
| HandBrakeCLI-1.8.2-win-aarch64.zip | 15.97 | 75a81d2c12e31135bdb52c0fbb2953d638ef487c989b04d4a04c9403deb33617 |
| HandBrakeCLI-1.8.2-win-x86_64.zip | 21.47 | 7fc6775531774609f15fce04dc5c9ebb4ca5a647d8694dd62e8736cbff66d060 |
| HandBrakeCLI-1.8.2-x86_64.flatpak | 11.46 | 689955210c5866a272798dc1c450ae891a59ad817013b82d3949dfbec0531f8d |
| HandBrakeCLI-1.8.2.dmg | 33.65 | 4dfc3d70ef5b60c86fd8cac87e2174eb6bac32a01f9c3e9c5e22f3cb122646c5 |

### Version (1.8.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.8.1-arm64-Win_GUI.exe | 16.41 | 2a3ac4406a6f3d85de2f5db2cdb8d83b76d7a33553ac2bebd587972280613ca9 |
| HandBrake-1.8.1-source.tar.bz2 | 8.96 | f411d54b1760b61b2361343ffa8f9d857f228cd477f885659e0322b619adee90 |
| HandBrake-1.8.1-x86_64-Win_GUI.exe | 22.68 | fa3b9064e1f1732a751bad9fa9512f50b9b39877aefc0604b46eb941488db6dc |
| HandBrake-1.8.1-x86_64-Win_GUI.zip | 31.46 | 5a25949ddba73822211bdab21d03a4956d567605d996d5956d1a755f7064d341 |
| HandBrake-1.8.1-x86_64.flatpak | 23.92 | 2415f1f3f7db11f10f70c6414e2fc82bfa1dc2c65dcaa3cc9e6225e656ee5099 |
| HandBrake-1.8.1.dmg | 39.46 | 6ce7a063acdd8c4c55b79543181d1e8ff251d0d40e8d4e573d218708473cd4a8 |
| HandBrake.Plugin.IntelMediaSDK-1.8.1-x86_64.flatpak | 11.84 | fec4d795dd821edf48b946c471584e1ebefd1f26a93b7369716e09747473841d |
| HandBrakeCLI-1.8.1-win-aarch64.zip | 15.97 | b17dd2da077bb4860914fbe17147503e520946a4551b74d993edab3f44a5c087 |
| HandBrakeCLI-1.8.1-win-x86_64.zip | 21.47 | c9612d89b49510236cc1705838d69fbc36d6169ee45555b74728cc6cbe46392f |
| HandBrakeCLI-1.8.1-x86_64.flatpak | 11.46 | 1682b15a6c964ab9f4468fa8f4f0ba5f6db2075864406ddfd3da0a6d3261d2a4 |
| HandBrakeCLI-1.8.1.dmg | 33.65 | 333f21c16eb31126b0d11a2eaa126a514b9dcd97bff7ee2ae009299daf2e217a |

### Version (1.8.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.8.0-arm64-Win_GUI.exe | 16.41 | 06ea7478842aa310319707894f79b50293fc89d96716298ccfd10dcca002e2fe |
| HandBrake-1.8.0-arm64-Win_GUI.zip | 24.38 | 722574331164383f68ace38558e311bd7de7facaf81d013ef31fdcf5ec4d80df |
| HandBrake-1.8.0-source.tar.bz2 | 8.97 | 8b1df7d6aa7aa3c2e12978f3473e301c4b60b4fedc749b75aa6f310b80310cef |
| HandBrake-1.8.0-x86_64-Win_GUI.exe | 22.7 | a75c643d7260bd49401c1d45e0a326cc3bfab3a03467d210169f086ebaad1c18 |
| HandBrake-1.8.0-x86_64-Win_GUI.zip | 31.54 | ad5b400b72e05a933527fcc3a0cbc9e238e8e994bcc2cdefbd36a431cd80109a |
| HandBrakeCLI-1.8.0-win-aarch64.zip | 15.97 | ee32adbc2632bada50d240aec95b9a78071c12ccfed14269d415043f52d05835 |
| HandBrakeCLI-1.8.0-win-x86_64.zip | 21.53 | 2afa343842b6c4ef4313771b5a89a78b8006e4fbefe59cc31fbea14e8886eb62 |
| HandBrake-1.8.0-x86_64.flatpak | 24.66 | f28e8b43245f1dc766fd2a326863217021913920ad53da842f7f5f42148a5b09 |
| HandBrake-1.8.0.dmg | 39.44 | e203108deaa8eda471fc6d27ca31b361cdd8bfe14ae41602d3581872e11da1a0 |
| HandBrakeCLI-1.8.0-x86_64.flatpak | 11.83 | fcd21381cd5cb9100e2990aba2c20113e1dbb749e9d2e5aed0eb9710eee359bd |
| HandBrakeCLI-1.8.0.dmg | 33.66 | ad7e25383a37b25c7d33a95593aacb85547594d526331db1b74399ae5df2c935 |
| Plugin.HandBrake.IntelMediaSDK-1.8.0-x86_64.flatpak | 11.84 | e2a7dbd994706585b31ae11a33b28f829fd5420e033e9cfe8b9ff4c386360f8a |

### Version (1.7.3)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.7.3-arm64-Win_GUI.exe | 16.7 | 78e5e2e7061136eb0066bbfa3759a27a45a20cd3280fa30e5fa369bd06a8d22e |
| HandBrake-1.7.3-arm64-Win_GUI.zip | 24.79 | ed5287721beacef72b171a4641dac65b42862825cb9899336a67fea3954a26c2 |
| HandBrake-1.7.3-source.tar.bz2 | 8.99 | 228681e9f361a69f1e813a112e9029d90fcf89e54172e7ff1863ce1995eae79a |
| HandBrake-1.7.3-x86_64-Win_GUI.exe | 22.54 | f80829d30029ba255675929587f2b6665de2790e52b24845b92d1427c8893264 |
| HandBrake-1.7.3-x86_64-Win_GUI.zip | 31.47 | 570eaec8e323cb7a44a107ee0089c27470f302fe16cb9d34a22b570c1087a4e9 |
| HandBrake-1.7.3-x86_64.flatpak | 23.75 | 73b798a9325a3f652692d33bc3a575dd39d2fd60507007367379ee40d6749a11 |
| HandBrake-1.7.3.dmg | 40.36 | a4db4c6bfb43cf5aa08c6c27f4a2fa24fc47deaf9c84b78c4185ea3fc9ac46ae |
| HandBrakeCLI-1.7.3-win-aarch64.zip | 16.17 | a6e184ae382448a2b3985685ab03cc4ea72b3a790cbc019d7213a1f80c1ebdbb |
| HandBrakeCLI-1.7.3-win-x86_64.zip | 20.94 | 4ac20aa58876dc173e1bb6c8f3bf2a75cbe5683482b62b839b514bc1f32c8dbb |
| HandBrakeCLI-1.7.3-x86_64.flatpak | 11.44 | c1b5a9aef7649fdfebaf9acf7c5a421eab25168220e05a8a33e89664e04dcf8b |
| HandBrakeCLI-1.7.3.dmg | 33.47 | aa6039c6e7a7bcecff333540459feee3d257b60b41a63f3562912be6b72ab4af |
| Plugin.HandBrake.IntelMediaSDK-1.7.3-x86_64.flatpak | 11.34 | 836e783e47514652c9c1b3ab9dd1249ecd9334eb98782aca1c158e787dbdd573 |

### Version (1.7.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.7.2-arm64-Win_GUI.exe | 16.45 | d4316622deb970c138a99881d18e9f3e9d1baf8dd405153799cebc74c247a68d |
| HandBrake-1.7.2-arm64-Win_GUI.zip | 24.58 | 89f716c19a6ba184f424e2c4c038a117d624026ab66ec7318013ad27fcb1aac3 |
| HandBrake-1.7.2-source.tar.bz2 | 8.99 | 6a0fa23420483a2d74e58f0ad9944931d8f2e65bee63cf17333cbd9cb560ba93 |
| HandBrake-1.7.2-x86_64-Win_GUI.exe | 22.52 | 6de8e290e4585039078421fb121bb2a0e36bf362ed85c0429c7354de06ff9cb9 |
| HandBrake-1.7.2-x86_64-Win_GUI.zip | 31.46 | 7e4c4bba3800caeab19a843384e38f295252cbfaf3550d61ee195f9f37c63403 |
| HandBrake-1.7.2-x86_64.flatpak | 23.73 | f87b4d00c55e2960531a66f65a8632ccd0aa14d2108165796eb4a4cbfdaddba5 |
| HandBrake-1.7.2.dmg | 40.35 | 0314d20d4aae26e9ae4ff23e80d323d9b345e184c8c71c5085f661824499bebd |
| HandBrakeCLI-1.7.2-win-aarch64.zip | 15.85 | 99dd1174ac791db9855256239c9d9ab43ee9f961bc76c515f1d79d30d290964b |
| HandBrakeCLI-1.7.2-win-x86_64.zip | 20.93 | 4b877f56ebd240d43bb0a94a024adf22cadc0121e3c438c80c343db995625a1e |
| HandBrakeCLI-1.7.2-x86_64.flatpak | 11.43 | 64a505d2a25394bf1d76ab6c971c64c6a0e2f6f63538176e3b47fb05d573c180 |
| HandBrakeCLI-1.7.2.dmg | 33.49 | 4211f704e8fa39968a85b23b880ee5bfaf7b575dca1fecfc94788fe449d38666 |
| Plugin.HandBrake.IntelMediaSDK-1.7.2-x86_64.flatpak | 11.33 | 792d548b9d96b003b83f403318726a062c7883129c5cfd6c9c1e47633abcd4f1 |

### Version (1.7.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.7.1-arm64-Win_GUI.exe | 16.44 | 6cebf6e7e023d9c48979317b467590d8bd3bbdbb05500f78ff66f56751ffc890 |
| HandBrake-1.7.1-arm64-Win_GUI.zip | 24.58 | bbe53ff7802c1fda793a8e53ff66662730d45627f415426882b5014d168ef8e1 |
| HandBrake-1.7.1-source.tar.bz2 | 15.43 | 733e42c8f254f6c2f8f6b40f0d3572fd49167ebf30742beae605effa16939edc |
| HandBrake-1.7.1-x86_64-Win_GUI.exe | 22.52 | 4e3c646e55d30bcf1d3e3e07e8a5ecaaf1eec34e6e1f4e4c0d071492b3f1666f |
| HandBrake-1.7.1-x86_64-Win_GUI.zip | 31.46 | 8661a5530b7cb5225a929c3cece9eb630d887c489b547c486df79da747f87e4d |
| HandBrake-1.7.1-x86_64.flatpak | 27.56 | d337e41c3d07b9bd4dd86b7761f922b9ec812f4dcc2974ab23f39f1d246a412a |
| HandBrake-1.7.1.dmg | 40.35 | 9df40a04846c51452da9e9dfdc7195608e959eaed32553010356e235357ce741 |
| HandBrakeCLI-1.7.1-win-aarch64.zip | 15.85 | e1c9629fe80f14e13ba816ba7f1b1c264023328672c091e4bd76ca35cf72e55f |
| HandBrakeCLI-1.7.1-win-x86_64.zip | 20.93 | 19136df751b7f9f25435e206e82a93f8f3c3aa0180f2fedf90ebb65aad07d117 |
| HandBrakeCLI-1.7.1-x86_64.flatpak | 11.43 | a85a26a9f2849cd2e6de8c0ff8caec81c6670eea1323c8d786513d0bac0f7ffa |
| HandBrakeCLI-1.7.1.dmg | 33.48 | 22a5a613d7340ab307f14f97989957842b5b33e1a60d1ffba719462adfe027c0 |
| Plugin.HandBrake.IntelMediaSDK-1.7.1-x86_64.flatpak | 11.39 | 9b328f6f1d6477304d22003fbec05ea492c3c69d32e74e09b486b8978867c0bd |


### Version (1.7.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.7.0-arm64-Win_GUI.exe | 17.76 | 36f39f4f579254e10040861227c0696f5ba2e25cc609d4a035c2e7b6184d793f |
| HandBrake-1.7.0-arm64-Win_GUI.zip | 26.06 | ffb72f249f5d6017ec0828c2ce96f0b1bd04f6f07121ffc036cc9f6172834f6c |
| HandBrake-1.7.0-source.tar.bz2 | 15.43 | 0a1ad417e921175417af0761dc47f7ba950c72b6351ec0dcbea5a5398bd6f6de |
| HandBrake-1.7.0-x86_64-Win_GUI.exe | 21.67 | a60ec80c7475caa726e6bde2b7448b1d8b67de8d2b08347d1d87ece5032c970e |
| HandBrake-1.7.0-x86_64-Win_GUI.zip | 30.34 | 7f3678f05384561777e06b6b14db392b4589dee1ec040e08b6ca2bd8517919ef |
| HandBrake-1.7.0-x86_64.flatpak | 27.56 | f4b263f7127e27527b7cb7ef658622472ae3aa92cf4adf5fc065dd01d4f4afcf |
| HandBrake-1.7.0.dmg | 40.4 | a712d2b865022293137e623296c281a4da0c8dbc4adb23a642783cc6c3237d08 |
| HandBrakeCLI-1.7.0-win-aarch64.zip | 15.85 | efc6912bde25e251a3b26ccfbf736a946323374a4255ae11d50b035f9f9c757a |
| HandBrakeCLI-1.7.0-win-x86_64.zip | 20.27 | 8406302b7b8dfe7aaba82ce277169eaebfc6b86bae02c65acc94f899bfbfd56c |
| HandBrakeCLI-1.7.0-x86_64.flatpak | 11.43 | 368d55a765eff7f5f1f4213781e1a70ab31f03c0de9e084006ab1b9841dd76a6 |
| HandBrakeCLI-1.7.0.dmg | 33.37 | fa906e1b8bb884f269f9c5e6dda91a09928299f51ecd894820eb2288131ffa2e |
| Plugin.HandBrake.IntelMediaSDK-1.7.0-x86_64.flatpak | 11.4 | 7a2e7149c713588b5609273c7688216d395468e0ef32741dc3dbad4f0a9c8ea9 |

### Version (1.6.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.6.1-arm64-Win_GUI.exe | 16.39 | e8bce5985c532fb5df0833c38678591aa7ccb40d5a5e44ca5b831a504fb3bcca |
| HandBrake-1.6.1-arm64-Win_GUI.zip | 24.38 | 8b4d5c4d21c59da5900c09a68e77c1068efe0891bec79fbc91153b3248c6c060 |
| HandBrake-1.6.1-source.tar.bz2 | 15.2 | 94ccfe03db917a91650000c510f7fd53f844da19f19ad4b4be1b8f6bc31a8d4c |
| HandBrake-1.6.1-x86_64-Win_GUI.exe | 22 | 7b3ab4a232913174b365eb918d7978852a7a36fd38d20d4bb42aa184f113a130 |
| HandBrake-1.6.1-x86_64-Win_GUI.zip | 30.62 | 09268732d21cc47d5787b6bef9a59f6c63a24529fea482660e4af82d1f9de07e |
| HandBrake-1.6.1-x86_64.flatpak | 28.71 | 2587b74301579ea3c127887d135ed3b8151c72b429e23566d4619771393a9fd4 |
| HandBrake-1.6.1.dmg | 41.32 | 3af46b84c1101f1a7c098581c1070d47263563c49f327c3e4eb28040885e6863 |
| HandBrakeCLI-1.6.1-win-aarch64.zip | 16.33 | 04b7abac123c05bc145a5c37581b552d4adaa224ef5d305addc4db663c7f5e8a |
| HandBrakeCLI-1.6.1-win-x86_64.zip | 20.83 | 556fc4e42bc024c04e90e02019f25f213c92ad876a9208c16032a124d00361f0 |
| HandBrakeCLI-1.6.1-x86_64.flatpak | 11.65 | b8e6b34da59cd4db04db783b1e3c033177ff6df5b0e6553a1018ff0e92873982 |
| HandBrakeCLI-1.6.1.dmg | 35.55 | b96fe8b363be2398f62efc1061f08992f93f748540f30262557889008b806009 |
| LibHB-1.6.1-win-aarch64.zip | 16.75 | 5a0d21bbf7ad632555e3009e9cd88cb694e98a9f08759490a0ab2e4f53e4a5b5 |
| LibHB-1.6.1-win-x86_64.zip | 21.4 | 8f46f4c961752d1b48676a4a740beeb141beb412955cb381f960ac83c9cf4378 |
| Plugin.HandBrake.IntelMediaSDK-1.6.1-x86_64.flatpak | 126.69 | 7a18f9d3215406aab2d46412fee460e8d662bfc62bf0ac8b05d07ee605d97c1c |

### Version (1.6.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.6.0-arm64-Win_GUI.exe | 17.95 | e998bb2bcb486f2fa9b45b588d15d3af9e1420abfa19b6cf69c7ccfebacb26b3 |
| HandBrake-1.6.0-arm64-Win_GUI.zip | 26.25 | 286b665d2b51938d9324c69108c9aff467ceffa0b1b437de61b334527104bfe7 |
| HandBrake-1.6.0-source.tar.bz2 | 15.23 | 7f23c76038b7bf329089d0eb33c14898400fcc0426e310e87dc11e538c103cda |
| HandBrake-1.6.0-x86_64-Win_GUI.exe | 21.95 | 7d9ff68493ce4fbe22d8c153ac35a996f7a18ce635f262dcb4c8a8e6bf4dad7d |
| HandBrake-1.6.0-x86_64-Win_GUI.zip | 30.58 | e3e2b2847470cc413dcac74fba691ab8dc082193a891e4c8664ad4f344fac093 |
| HandBrake-1.6.0-x86_64.flatpak | 28.7 | 897e8c2142a6a4bcd310f9df1340ff57de8678a16e43e27a8aaa89cfd6941983 |
| HandBrake-1.6.0.dmg | 41.32 | 60e27cfb9c14daca790e9b1db0ed87de14830c424c6d68b8bae7d3ad4901f719 |
| HandBrakeCLI-1.6.0-win-aarch64.zip | 16.34 | 9c716d3041fc6f0755837fe4ccd716b5b02cf9c0f8d19128928f664cfa4562d9 |
| HandBrakeCLI-1.6.0-win-x86_64.zip | 20.79 | 72bdcceb44f3e05bdc8b98d2a2b8449ef78db9805d1b06b363d66e7787d7e62a |
| HandBrakeCLI-1.6.0-x86_64.flatpak | 11.65 | c4de4bdb22d485adb0bfd989b83fa4396da07a3f339289a04af99235d4587ef0 |
| HandBrakeCLI-1.6.0.dmg | 35.55 | 711d15c71e4c76aab42b0d2db9a72a4f53675eb9940042805b02d42aab95dfe1 |
| LibHB-1.6.0-win-aarch64.zip | 16.75 | 115a88fbc354cd1a2d312bedc58bf0cea918f33dee9792838510dc92577b836c |
| LibHB-1.6.0-win-x86_64.zip | 21.36 | 31c485144e4f18e443b2ce973c68a9700efc26556dec9acb52950411d223c3c9 |
| Plugin.HandBrake.IntelMediaSDK-1.6.0-x86_64.flatpak | 108.67 | 99dcb1149dd03d1fc6585025d139b121da9a4d83433c0d01942582d7102f05a3 |

### Version (1.5.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.5.1-arm64-Win_GUI.exe | 15.27 | b5468cfb3e8d469e72a68a28f57624ad287e5b22c7407582c1aed4193ea70299 |
| HandBrake-1.5.1-arm64-Win_GUI.zip | 22.8 | dc9e8395945778d6819bd0063ab21bd666dbc9abfd93130d4900652c80c36350 |
| HandBrake-1.5.1-source.tar.bz2 | 15.39 | 3999fe06d5309c819799a73a968a8ec3840e7840c2b64af8f5cdb7fd8c9430f0 |
| HandBrake-1.5.1-x86_64-Win_GUI.exe | 19.49 | 01167a96a338cb394ee2e339545379cd156dfe4b1837af64764a08279f8af33e |
| HandBrake-1.5.1-x86_64-Win_GUI.zip | 27.44 | 69e499d88df6f77a5ce663c8f5ae3ff2e6210a908152a7c437d10bca7294d0be |
| HandBrake-1.5.1-x86_64.flatpak | 23.26 | 23a459b3dd02c4ccd9c53c4c1585a452e7557d6011be276740afa6634a2ca66f |
| HandBrake-1.5.1.dmg | 35.91 | 767cb16314e3869c42cff78db92bcad7a7faa861c70f97b1326fe3686c62b61f |
| HandBrakeCLI-1.5.1-win-aarch64.zip | 14.64 | dfcc82e756ddbc67ba3d71fcf67377d06f21aadf1c54a8413797e6398294d49d |
| HandBrakeCLI-1.5.1-win-x86_64.zip | 17.45 | 496e91f1341095305e46f331463281e93fabed926381d28b79a2bd3785c49954 |
| HandBrakeCLI-1.5.1-x86_64.flatpak | 9.8 | 61ec9503d8e656bc16d1d5e220497491eb9ae4dc484a51c4d79f365b164ba509 |
| HandBrakeCLI-1.5.1.dmg | 32.06 | 328ad1fbacb855b644b63899450c004cb18e5e819ad519549c4c4bc863a60f90 |
| Plugin.HandBrake.IntelMediaSDK-1.5.1-x86_64.flatpak | 58.31 | 61768dce2776df0220d18477e2f5bda8e7512583bff6e994157e691f532efe46 |


### Version (1.5.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.5.0-arm64-Win_GUI.exe | 15.25 | 42a8520911a70d46fcd9b4358a79d69cf36f71044a64df483daf01ec66ad2c58 |
| HandBrake-1.5.0-arm64-Win_GUI.zip | 22.8 | a3d67b951b20a378095f1c3cedc3e451d8ce7043fed37672a44789f3ead575c3 |
| HandBrake-1.5.0-source.tar.bz2 | 25.94 | 72d79e8e0c6759f5855407c9b4de4273eb5fb6cc363238bf8d9a992c4b2a3c1a |
| HandBrake-1.5.0-x86_64-Win_GUI.exe | 19.49 | a9be0870c7da8f4653d450db2a3d2812663cd6605fb544467aba9fbf9f07f7aa |
| HandBrake-1.5.0-x86_64-Win_GUI.zip | 27.45 | e98fc3b1bc655a28195625b9c65c31f205667b2ebeea13e5b1fd7ab650a154ea |
| HandBrake-1.5.0-x86_64.flatpak | 23.2 | 83166499b5953a0ef51ab4e79af9efbda2e29edc77f5ab1c30ee9bc116273b26 |
| HandBrake-1.5.0.dmg | 35.91 | 2f6fb11ae55f18e8b146ba36dde06f52d2f9f09e4236b17f8a1d3f6af64a76e8 |
| HandBrakeCLI-1.5.0-win-aarch64.zip | 14.64 | dbf2c4fefd435a3d057e6f501046fc6860aad399490382f29145efcf99cacd32 |
| HandBrakeCLI-1.5.0-win-x86_64.zip | 17.45 | 48b1a4f3564c508579af4f50b47248ebf53e648a32ef784e1fd62cf2e653db71 |
| HandBrakeCLI-1.5.0-x86_64.flatpak | 9.79 | d93c9ccd9ff260df02d81b03bb8f52262007832097badd684611d6e69b34e179 |
| HandBrakeCLI-1.5.0.dmg | 32.06 | 3d484ccc900d0f96c10157eb32741c4567e7f32b2073e7f0a3963a00a3a9e5a6 |
| Plugin.HandBrake.IntelMediaSDK-1.5.0-x86_64.flatpak | 58.31 | 08cbbb7ee7f9e5be0a24d8ffbfd59f8d93d1bb9507b9e78cdc9065bea7247339 |

### Version (1.4.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.4.2-arm64-Win_GUI.exe | 11.36 | a705547e7cb52ab87a1d9a2ea9419e738daa0285a9f11c66a91db82c5da4e457 |
| HandBrake-1.4.2-arm64-Win_GUI.zip | 16.27 | 1d611c5b0af6b27635081918987fef2166b45a323e98fa2b175e9978708ca667 |
| HandBrake-1.4.2-source.tar.bz2 | 15.25 | 8b8e81b7dc2e3180f4e94e8c7f5337d2953f69f0d983ccce48096e29ed6dfb61 |
| HandBrake-1.4.2-x86_64-Win_GUI.exe | 15.53 | 8c5a719a2a6677b37641e39853f17ef6134345fa21fd89bac50566b132f48306 |
| HandBrake-1.4.2-x86_64-Win_GUI.zip | 21.41 | 5008b5494b57b637d3a3102acfa6a62ad6d6147f346ef016b88243c56ea043c7 |
| HandBrake-1.4.2-x86_64.flatpak | 23.68 | e3e25fd7c7b0861813e7c5510b03323a07b7e6f0c858e18fcaf106cf0b6e9fe3 |
| HandBrake-1.4.2.dmg | 36.84 | e43598496f2fab5bae107ea4795801a4ff48996e53d0bbcddd3ce85b1a78ccaa |
| HandBrakeCLI-1.4.2-win-aarch64.zip | 14.58 | fd7495198ffe7abd66bbd5deb8a7b38283195aeb14fbc51c682bf45a8ad6fa19 |
| HandBrakeCLI-1.4.2-win-x86_64.zip | 18.25 | 399ef8d7709204a74f270bcf7cd3833ea14557879dd384a610482f5d421b023e |
| HandBrakeCLI-1.4.2-x86_64.flatpak | 9.7 | f24dfcd932e0b7d9216037d0a25103ec41b8b41bce3002abc862ef94a1544030 |
| HandBrakeCLI-1.4.2.dmg | 32.48 | 0e1a014861cd12dd7b15f255700a0bb3809dd397881d3859129ce075be0aa6f0 |
| Plugin.HandBrake.IntelMediaSDK-1.4.2-x86_64.flatpak | 49.67 | 796328e4d1c2aeec690da47ec142d119de0f4a4919cbca7b33a3a4e77449bf9c |

### Version (1.4.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.4.1-arm64-Win_GUI.exe | 11.35 | 796871cd83f1243f641f2ba0032ef84f5d6b618faa0c2d1873bbdb85416c0f15 |
| HandBrake-1.4.1-arm64-Win_GUI.zip | 16.26 | 650553e0946c6ff057145b42d06b094937410386166499ff7428a2505599d147 |
| HandBrake-1.4.1-source.tar.bz2 | 15.25 | 39a0aecac8f26de1d88ccaca0a39dfca4af52029a792a78f93a42057a54c18f6 |
| HandBrake-1.4.1-x86_64-Win_GUI.exe | 15.52 | fb0d2788f2bd9789e3ed5a533691d3e6fbea394e9435c3881f57613fe1ea8af1 |
| HandBrake-1.4.1-x86_64-Win_GUI.zip | 21.39 | 2e58282e1a6966138b11624eef36c778fb2aeb14a1485e35675d599103598d2d |
| HandBrake-1.4.1-x86_64.flatpak | 23.75 | 960706d52b7f96eeaccec81268ab6509264e5225f77baabbba5e8552146510a2 |
| HandBrake-1.4.1.dmg | 36.58 | b8371ee8a2b92427719dd5fa4bd43255efc80e9cfd96f8197e444e7c6ed85adc |
| HandBrakeCLI-1.4.1-win-aarch64.zip | 14.58 | 2048994fff58f9cb8c94b2e884842e09c80a206fa077376e048be27732cb8163 |
| HandBrakeCLI-1.4.1-win-x86_64.zip | 18.25 | 2fdd406a736588e1ec12978a0417f8e6495495e44bbc02a9ef191ee2e4c17013 |
| HandBrakeCLI-1.4.1-x86_64.flatpak | 9.63 | 7203aafa035b49d6c087961d86e442cb5bf641f5e46c132ddff59eda2a60736b |
| HandBrakeCLI-1.4.1.dmg | 32.35 | 4af30f966856469a360b9b3ae413ce01927cc57687f9892dbbc173ca13ca3b72 |
| Plugin.HandBrake.IntelMediaSDK-1.4.1-x86_64.flatpak | 49.67 | e105e0e732bc3bf8aa31b6ad97a87c3ac3b4a8982090a98d45d221f515fd2938 |

### Version (1.4.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.4.0-source.tar.bz2 | 15.23 | a871e5d95eaf616f27454d4d4eed3b4bea6be4ffd21f0dc16ed845132e0621b2 |
| HandBrake-1.4.0-x86_64-Win_GUI.exe | 15.5 | 6a11ff32517b79a39c28bd969b0f93ac28336d338311c983fee7aac0bfbb84ca |
| HandBrake-1.4.0-x86_64-Win_GUI.zip | 21.72 | 7b9a9a5179c4139083652f166e23766d7a0f6cbe7cb239a6852956bcb48a6512 |
| HandBrake-1.4.0-x86_64.flatpak | 23.66 | b98cd67d10dcc0a060c76c6bf0e4f15b9c6204a3d590b71f93aedcd1779bfea9 |
| HandBrake-1.4.0.dmg | 36.58 | 1dd4d6be8b25e12fd4fbc370dc084a0855243f3d8e157611ba7dcdba3a41d1a6 |
| HandBrakeCLI-1.4.0-win-aarch64.zip | 14.58 | 8dfe6096ac3b7bf0197446d1bafe97e81d72fb3d0b4d3c80ee75ab03c64b138c |
| HandBrakeCLI-1.4.0-win-x86_64.zip | 18.25 | 5baaa7dcac9d353ffcb8c4516a6674823ab06361e0153454f5c6ad664e25870c |
| HandBrakeCLI-1.4.0-x86_64.flatpak | 9.69 | b7b6331edc2630f04e4fcd3d0120db990cfa0790ee49fb1e3b0c2a7320ea1904 |
| HandBrakeCLI-1.4.0.dmg | 32.35 | 17e51c52f29142b94c49c744afe2b4b80c20176309cd04a2234b79f10f35f1f5 |
| Plugin.HandBrake.IntelMediaSDK-1.4.0-x86_64.flatpak | 49.67 | 8e4704d47a5f3e7683075bfb97b441edb89f743bebeddd35d751a11be392add5 |

### Version (1.3.3)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.3.3-source.tar.bz2 | 16.03 | 218a37d95f48b5e7cf285363d3ab16c314d97627a7a710cab3758902ae877f85 |
| HandBrake-1.3.3-x86_64-Win_GUI.exe | 12.91 | cd71e213d3d334215aa7b56199b62189bf1b64a75c04ea17dc2a7d0469c0aab6 |
| HandBrake-1.3.3-x86_64-Win_GUI.SafeMode.exe | 12.8 | f731ee03f00bfbdb08d03adea6dc6a643bf055f3e3c08cd5cffca077dfc92824 |
| HandBrake-1.3.3-x86_64-Win_GUI.SafeMode.zip | 17.17 | d35eda8960b92164315c3170edad67b14b69079f347279eb548b2ebde6436e8d |
| HandBrake-1.3.3-x86_64-Win_GUI.zip | 17.3 | 412e6c861d8363ea86f4beda8da484adb99c158c203a5cf23db9354549ec33b5 |
| HandBrake-1.3.3-x86_64.flatpak | 22.42 | 8b805312ab93b4d2257045b1adea8117d2262d1af5639c6c240cca1f244ec2c2 |
| HandBrake-1.3.3.dmg | 20.25 | 500cb924de7a3cc3a95cac4e69f303fc0623d3524fe59ac4ee4160ff43d56af6 |
| HandBrakeCLI-1.3.3-win-x86_64.SafeMode.zip | 15.9 | 8a075ed5539123fa2009d849195fae2dc565872ce182e22c0db39916f56eb202 |
| HandBrakeCLI-1.3.3-win-x86_64.zip | 16.02 | de39031fd2fc068f1862f7f032a94f5330f1881f0a474c4cd7d4849752f93cc7 |
| HandBrakeCLI-1.3.3-x86_64.flatpak | 8.96 | 1192385cff1ecfda79f88d9bbaefef025cf9b5bd286c2d3e6b4c05f62337caba |
| HandBrakeCLI-1.3.3.dmg | 16.95 | 833b6cd98a2e43121d1de2ba0d7d9b4dbf76244967d3cdbaa2fc3cd1a3500f0a |
| LibHB-1.3.3-win-x86_64.zip | 16.45 | 483082d2372f52d4f0b2fd2388c708c57da9caec41162913b5f49cd76f8904f5 |
| Plugin.HandBrake.IntelMediaSDK-1.3.3-x86_64.flatpak | 51.14 | 179bcc459e4a0a0004509ed98261da653aa4087c82b785ff7d3646fddd201f2c |


### Version (1.3.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.3.2-source.tar.bz2 | 16.03 | ec6feba97f426d545ec56cf1472eae5795d768bc1aec56c23bb76fc6b2ecf270 |
| HandBrake-1.3.2-x86_64-Win_GUI.exe | 12.91 | 78f6727431f9065eb3dc3297ffd5cf2822d8866e51a8915a3853633bcea32e8f |
| HandBrake-1.3.2-x86_64-Win_GUI.SafeMode.exe | 12.81 | 167502b51e40d9b3fdd2edda4f1b157a4dc7cde21a840baeecc1694afd51e49d |
| HandBrake-1.3.2-x86_64-Win_GUI.zip | 17.7 | f2adb660ff24aa62677aa5a67421e76e0c588f9a5567f74819384a351574d2e7 |
| HandBrake-1.3.2-x86_64-Win_GUI.SafeMode.zip | 17.82 | 8623c6e5dc76d209e478392e847bb8b2c24059388090d51c0fb18804c661c313 |
| HandBrake-1.3.2-x86_64.flatpak | 22.34 | a2dfa3bc39e246e9b15d08082322101eabc0b81008d05eda273140ff110bbb07 |
| HandBrake-1.3.2.dmg | 20.25 | f3680d583a1c1ebe0e0a5316ee22d224d48cb3c5be14af29b14ab9071744184f |
| HandBrakeCLI-1.3.2-win-x86_64.SafeMode.zip | 15.9 | 153fb576503d93bfece49aa8487a3f4c074dd3ea4c801a06432ac93635bc2f4f |
| HandBrakeCLI-1.3.2-win-x86_64.zip | 16.02 | 775dd05fa255e5af5dfa14c64b8a2822f255dcd4d8f82c1dfa19ca3ed6c9253a |
| HandBrakeCLI-1.3.2-x86_64.flatpak | 8.94 | dc560d12ce16895880593d589e3654312940dc9720e765481d671fa1afb8ab0d |
| HandBrakeCLI-1.3.2.dmg | 16.95 | d5bd412fb9b3c1a7ee7c83c5f205c686620dc0cfb15b606abc9ae518d27c13a7 |
| LibHB-1.3.2-win-x86_64.zip | 16.45 | dab9a7e2872375be631ee3f0508336110930a828b73419587eb2afa8ecc5f347 |
| Plugin.HandBrake.IntelMediaSDK-1.3.2-x86_64.flatpak | 51.09 | 33d620e3641291f9bc6c398d7033ed8937b86e5ca023796f6311b59845d22c74 |

### Version (1.3.1)
| File | Size | SHA256 |
| ---| ---| ---|
| fr.handbrake.ghb-1.3.1-x86_64.flatpak | 22.41 | 118c50369c379efb7cc6bbca7fc9775500f09789f11c9394d4365abf54447829 |
| fr.handbrake.HandBrakeCLI-1.3.1-x86_64.flatpak | 9.02 | 3599215a7cdb00e473c26e752a9221e57fe440bd6e88da52d883d450f76231f8 |
| fr.handbrake.plugin.IntelMediaSDK-1.3.1-x86_64.flatpak | 35.27 | 4a18fc49d89501a6744a4ac063d16d499c53632808b0611d0c937778756976e7 |
| HandBrake-1.3.1-source.tar.bz2 | 16.04 | c005de993af4123babbb60f7d12f6ff46fb7eea26ff0a3556034683901ce2c27 |
| HandBrake-1.3.1-x86_64-SafeMode-Win_GUI.exe | 12.48 | f63347fc9539990f5197976ebf9302fea141cbdd5c95f4ef2f83bdc9b4f49cc3 |
| HandBrake-1.3.1-x86_64-Win_GUI.exe | 12.91 | 2f31591fd581240b466e32e27953afa34bf8ed86ef0767e2291956955691a4c3 |
| HandBrake-1.3.1-x86_64-Win_GUI.zip | 17.56 | 28aeadce4be7211d378659747a2ac1f171d8788e390ee90c99c4eb7dc5f31674 |
| HandBrake-1.3.1.dmg | 20.2 | b713ebd6185a4836129fa520c94a2197325f5132d80056358b258ab5f471a26e |
| HandBrakeCLI-1.3.1-win-x86_64.zip | 16.02 | 489f9b2aa3f3127e71c90e7e216e52e5288ea9ad317ec5628f06f85d7c37a1e7 |
| HandBrakeCLI-1.3.1.dmg | 16.93 | 5b00ed09c9e429d22e7ddda6afc1b3408535cbb0fa29e6d8a4c75ddbb2c27fd0 |
| LibHB-1.3.1-win-x86_64.zip | 16.45 | 4b2d0022f672f7aebdc9a60fac1b34b0c4ea693c9d82e26e64a325576adbda6a |

### Version (1.3.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.3.0-source.tar.bz2 | 16.02 | a9a82eb5ca04a793705b3d7d11cefa29946694eeb13b40161446aaca35b31d96 |
| HandBrake-1.3.0-x86_64-SafeMode-Win_GUI.exe | 12.3 | d40f3d15924049b572813045580714e87d3592f51499958bc3bf25060de887c5 |
| HandBrake-1.3.0-x86_64-Win_GUI.zip | 16.58 | 676fbd7fcbf4b3994226c5dcdb173e7b338e2c515cda2c7beee0ad6afbdce197 |
| HandBrake-1.3.0-x86_64-Win_GUI.exe | 12.41 | 389ea825d7f5ff63d7af68daa701c25eee8126732e176686a6c065dad1334df4 |
| HandBrake-1.3.0-x86_64.flatpak | 22.34 | debd037836c9fa8c8cb6d3d3ea2b4bb0ffb3242001a3d51e827372fe70237ffd |
| HandBrake-1.3.0.dmg | 19.42 | 6789cdd2054bccb1d623d0ff32e4246d4d4c49c21cec85a7d1ea5922b5075a55 |
| HandBrakeCLI-1.3.0-win-x86_64.zip | 14.99 | 34743972b525e576f97ca6c43a664e75d2b1ea3b50dbd4e373c773aef61b4589 |
| HandBrakeCLI-1.3.0-x86_64.flatpak | 9.01 | cfb904511ee2f1f35a9065cf5e49adf9c4167318b54e85ed70b197311eda19d4 |
| HandBrakeCLI-1.3.0.dmg | 16.17 | 358c45b2f2c6cd900f2a0c33af30ddf9d44ca8ceaf9aa374614be7febcdff5ec |
| LibHB-1.3.0-win-x86_64.zip | 15.41 | 12d3922802474a0880744564d6c607c8eb178277644d21c1fb596dac07e4e44f |
| Plugin.HandBrake.IntelMediaSDK-1.3.0-x86_64.flatpak | 35.28 | 0d85c61f04d18c24d164905548317fcdf9440ec7a7435df4f65da729718e2a08 |

### Version (1.2.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.2.2-source.tar.bz2 | 17.18 | df6816f517d60ae8a6626aa731821af2d1966c155fa53b2b9a06c47f3c565e4c |
| HandBrake-1.2.2-x86_64-Win_GUI.exe | 12.76 | f65009afe762d86ea3322d9170277fbb1e3084622d4fd8575e3eca9418c921fc |
| HandBrake-1.2.2-x86_64-Win_GUI.zip | 17.57 | 7c16f55a5d7a63fb311095122cfca9567657da999b5e986416e07f40477a0946 |
| HandBrake-1.2.2-x86_64.flatpak | 22.82 | 134b3b4bb50f10994421bfa5d45a619e171d91d56c718d088d1a075caa241fc0 |
| HandBrake-1.2.2.dmg | 19.69 | 690e5bb3cc668b6e4c74bdbe43095c3693e55a06c1e5f1b330420f7c2a406c8e |
| HandBrakeCLI-1.2.2-win-x86_64.zip | 16.4 | e5f2f510d56fcc199faa2a29cefae9b0fa8a7928f55114bcd40ad337fb8e0671 |
| HandBrakeCLI-1.2.2-x86_64.flatpak | 9.05 | 014cf565ca2da207252c5886b60f9a56ec41b7c80fecff05de5c67ea8861d762 |
| HandBrakeCLI-1.2.2.dmg | 16.41 | 44a7ede855a1866c2886470b5c3453a493577f8e2e868ae7cbf0d7068172a722 |
| LibHB-1.2.2-win-x86_64.zip | 16.74 | fed7e8a693016e803419e706e75b939fa93dca48bb7dc1aca52440f0d3f4b55d |

### Version (1.2.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.2.0-x86_64-Win_GUI.zip | 17.66 | 1914a241d4aa35e3366ab590b5779b5cc556ba8218d3a27b0a131de3e5a41749 |
| HandBrake-1.2.1-source.tar.bz2 | 17.12 | 00316eec7bb29b88b8dd11b14581c99c35fd7a315f5bc8cc7f1eb144b2fa783d |
| HandBrake-1.2.1-x86_64-Win_GUI.exe | 12.75 | 455754f5221cfa2553d357cdc6cd911987afa9c8178f4adc09cee720f02a403b |
| HandBrake-1.2.1-x86_64.flatpak | 22.82 | ffabc5b81b11619f5756c1f64c666d1fecddf12e430e5fecdbd54f1335b7e0b5 |
| HandBrake-1.2.1.dmg | 19.65 | 38ac310eaa7dda470d170093da3d68d111f042647d1a822b9818e83708c261fc |
| HandBrakeCLI-1.2.1-win-x86_64.zip | 16.4 | 8fc4437573c5537004f714ee121d9f78c971c2d786f4cd99b3f58b9676032f38 |
| HandBrakeCLI-1.2.1-x86_64.flatpak | 9.05 | 8597cacd3950ff7650aa9ef08993d0914ee4398161d033967de533ece37469ad |
| HandBrakeCLI-1.2.1.dmg | 16.41 | 38c02a45b3ac7956bab8cc9f4c5a296f19c05a98ccb927138928d536e1602501 |
| LibHB-1.2.1-win-x86_64.zip | 16.74 | 576b71ad27d310784285dc3426478edd8c5eecf89f3b1bc24975d7673392dd4b |


### Version (1.2.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.2.0-source.tar.bz2 | 17.04 | 113b398a50147d48c8777e6ff2c4de6825af5f1079b3822e41bf0eacec9c940d |
| HandBrake-1.2.0-x86_64-Win_GUI.exe | 12.94 | 5bae36eeb01d3dd65bf00d9f0634376c89fc17fa05a04ff273ae8c22d1f25239 |
| HandBrake-1.2.0-x86_64-Win_GUI.zip | 18.2 | 0171b65d14bd6b30fc59b2f4f5604e7a3312ca1def34b6bb14112ecd40203a6c |
| HandBrake-1.2.0-x86_64.flatpak | 22.7 | fd9e3cc2d849bbed281ea0d4914382eefe62550433ef0f83a633925d7ef201d3 |
| HandBrake-1.2.0.dmg | 19.65 | 60b396be7953caee896c1abbe8dc96d851c6e0d7be5455eeef69c7073872c53f |
| HandBrakeCLI-1.2.0-win-x86_64.zip | 16.98 | bd12c0b5e6e0ef562e0123cae7de9c6988b1d17e7e8f90f48c88931d9dc4d5a9 |
| HandBrakeCLI-1.2.0-x86_64.flatpak | 9.04 | 2be4666782f3e7b81340c78c11480aa3703f9133c287daa70916d37fd045e058 |
| HandBrakeCLI-1.2.0.dmg | 16.4 | 5267f6c650c76c3aa97419600a56addbbcb172cbf7a426593a6b2952c92137b5 |
| LibHB-1.2.0-win-x86_64.zip | 17.32 | b254152fc571e13512e6ec66ffd27626d075063d3d17a2e2e9005e712f845ba8 |


### Version (1.1.2)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.1.2-source.tar.bz2 | 14.58 | ba9a4a90a7657720f04e4ba0a2880ed055be3bd855e99c0c13af944c3904de2e |
| HandBrake-1.1.2-x86_64-Win_GUI.exe | 11.18 | f4cce05a18402d9dfa768529cabac2dd721b733cb0d631b940125d6a94bf1a0e |
| HandBrake-1.1.2-x86_64-Win_GUI.zip | 15.97 | ded98899ee3a9bbf648040ee5064e70de9582c374cf3cb52c6fdbd6f2f67c5c2 |
| HandBrake-1.1.2-x86_64.flatpak | 18.15 | 801f8ed6c5149bcf8619a169b6c612e8a5bd27aa4a8d05d4f62c7973aa3d3fcc |
| HandBrake-1.1.2.dmg | 16.29 | 181feb443687d84b15cc8da7cc43183fb1b88a62c8b4476cf77b948a6406b368 |
| HandBrakeCLI-1.1.2-win-x86_64.zip | 14.89 | 8b275a6584a3a2d01244d4c372bf002ed6a9fc86189dbc18ff7a3204851c4fcd |
| HandBrakeCLI-1.1.2-x86_64.flatpak | 6.88 | 45a00f7480a8611886402f7f87fb5552cf33046d517f36756ff8342b4b4ddae5 |
| HandBrakeCLI-1.1.2.dmg | 13.01 | 0251e0824bb0c24726012ced40be4271d7af0494322997de6a3f6fcb257a3d00 |
| LibHB-1.1.2-win-x86_64.zip | 15.16 | 63b5876e843604926178829cfa8e2c9d0c6172022e314baa04e4362a45761423 |

### Version (1.1.1)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.1.1-source.tar.bz2     | 15.3 | e3390c5fd901fb06d72e29c62a63d373d5fb5b3467295d114d815ae7b78a9d7a |
| HandBrake-1.1.1-x86_64-Win_GUI.exe | 11.7 | 7295a2934a37d9fe4dcbf97539cbf6c743f896dd91c7114ba827df7103b044e4 |
| HandBrake-1.1.1-x86_64-Win_GUI.zip | 16.8 | 415afbe7f4b6e3ab0368ad74ae4ae5a65023beb70b3bb7855da819eee55315e1 |
| HandBrake-1.1.1-x86_64.flatpak     | 19.2 | ccdf5d7bb3b832972245219f246d724db4061465ee14c0e938d33cd82e478c1c |
| HandBrake-1.1.1.dmg                | 16.9 | 309f2c87d8d63819b1f6074dfd6e7827eb5c98cba56e08a8113413cfb984cfd9 |
| HandBrakeCLI-1.1.1-win-x86_64.zip  | 15.6 | 89a84259d7a4b285cf9f4c4e73b1f782b6442dd69f0add51b437d5136cf52f34 |
| HandBrakeCLI-1.1.1-x86_64.flatpak  | 7.12 | 9822b04c3f0d3f9ba44ae67da401e0d94f5c9cd80a75f14e72e1369639008f9e |
| HandBrakeCLI-1.1.1.dmg             | 13.5 | 7098083141a685e1a6464942017c86a3ee13275ca6814fb31cf37b6fbe2d1dc0 |
| LibHB-1.1.1-win-x86_64.zip         | 15.8 | 72586788fe53d783059b3a93f8051f8abf828756e2113fe89b30500d4eb2cd03 |



### Version (1.1.0)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.1.0-source.tar.bz2 | 14.56 | a02e7c6f8bd8dc28eea4623663deb5971dcbca1ad59da9eb74aceb481d8c40da |
| HandBrake-1.1.0-x86_64-Win_GUI.exe| 11.15 | 9cf7c0813f91e16218eb770f834380cad0d1641d93ba93926702562bd9d2eece |
| HandBrake-1.1.0.dmg | 16.12 | d2457954cab59a7bbc58f0c12a2b03e262f6d2eb5e7b43960ab04e87531b1e33 |
| HandBrakeCLI-1.1.0-win-x86_64.zip | 14.87 | 8a8b5370f4c0f397b5bc7ff626c29e68bcaf48993819044b2082f7c6632f74ff |
| HandBrakeCLI-1.1.0.dmg | 12.89 | 006945a4cd98de2b227a9db0aa25107379c60404a4d3da06f98360c505f21715 |

### Version (1.0.7)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.0.7-i686-Win_GUI.exe | 9.85 | b35000df800b522bb48d0e8991fda009015e9335835977513850e35eb777c9d5 |
| HandBrake-1.0.7-x86_64-Win_GUI.exe | 10.22 | 3d63e96ba3e0e538d6d7fce86070fa5621b2bcd89123d53d25bbe625b7e7c4ba |
| HandBrake-1.0.7.dmg | 12.71 | 6d2e5158f101dad94ede3d5cf5fda8fe9fd3c3b9  | 3cd2e6228da211349574dcd44a0f67a3c76e5bd54ba8ad61070c21b852ef89e2 |
| HandBrake-1.0.7.tar.bz2 | 12.36 | fb5907840c0688e0692f092ecc592af8a6fa7e55  | ffdee112f0288f0146b965107956cd718408406b75db71c44d2188f5296e677f |
| HandBrakeCLI-1.0.7-win-i686.zip | 11.08 | 152046b12d17c576d68eedecf5231001fafbc660c27ce52075b7a48d8ca91c8a |
| HandBrakeCLI-1.0.7.dmg | 10.07 | 9c954eb29eeea863b3b330bcf72c9fc31af8e115dad7f83858af5b843a0f9c11 |
| HandBrakeCLI-1.0.7-win-x86_64.zip | 11.81 | b00c00520705e05bfb42701b4121de8e56c9c283af2b30d42ce10b24823519e0 |


### Version (1.0.3)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.0.3-i686-Win_GUI.exe | 9.7 MB	 | d515be89d06189df2383d55dd18bb4577b89462220e31dacf04c9df0b556222b |
| HandBrake-1.0.3-x86_64-Win_GUI.exe | 10.0 MB | fcf38bac7721783c610fa7ae7748d4f0ed30359cb2ae69fbf147e74b1677c0b6 |
| HandBrake-1.0.3.dmg | 12.6 MB	 | 0db04efca99317a57a85477e06f8d96319dcbd0b22ce939241109a13ab2af93e |
| HandBrake-1.0.3.tar.bz2 | 12.0 MB | 591fb489edd6146136f0a92f895c2098365f612ad308d5ff9dc83223ad73ed27 |
| HandBrakeCLI-1.0.3-win-i686.zip | 10.9 MB	 | 44df91708721dd131a504bd4b23f6b4f0ab582e88f6d91f87a28b260c27b8d18 |
| HandBrakeCLI-1.0.3-win-x86_64.zip |	11.6 MB | 64cf72ce281a1abaf52924f5f531f4037311e6ed4dabc0ba8e7130f08f8c00fa |
| HandBrakeCLI-1.0.3.dmg	| 10.0 MB | 74f6c32b817eda5eb5543975ab961210299e6e5903185ac312acf1dfd6836c4c |

### Version (1.0.2)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.0.2-i686-Win_GUI.exe | 9.71 | a7784f56ef28195930cdcc58b9b488c2379ba60bc57eb46a56271b12efed2b28 |
| HandBrake-1.0.2-x86_64-Win_GUI.exe | 10.07 | 41a174c78842917fd7a7481759b9bb31ed50894f9db3487426d1cee28b8c8d49 |
| HandBrake-1.0.2.dmg | 12.64 | f433d50e180f8a8ffc74422c2967c273d71bbc304987b26927eb87ef043e1a93 |
| HandBrake-1.0.2.tar.bz2 | 12.01 | 18e4563cc150309df03f7e73462b823ba2eca61644a7a536c9930611f3f9aa1e |
| HandBrakeCLI-1.0.2-win-i686.zip | 10.93 | 7e40cc61ac1537b60ba214bce3c83d36062b4edc1292854028e7873963efd908 |
| HandBrakeCLI-1.0.2.dmg | 10.05 | 0b5c0646a6858fb3fae66b584cae133b1526f0514ada794c4bd109de66b431b0 |
| HandBrakeCLI-1.0.2-win-x86_64.zip | 11.67 | 419393cc99da1a0167b620b8705dddfce0c50f3f56900c45afc302806e1e032d |

### Version (1.0.1)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.0.1-i686-Win_GUI.exe | 9.71 | 7eb4bf518537783128d64a78d6a2fc116fb7bc16b431e759da41a3dc83efca69 |
| HandBrake-1.0.1-x86_64-Win_GUI.exe | 10.07 | 1d4abe165716a1f022132d8addd185417b2d51eb70eeb4c5a7f19ad02a95712d |
| HandBrake-1.0.1.dmg | 12.64 | 27f936ef028c9d20ee5da2b23c7352968c98226274ca43f3bc1571cf71820673 |
| HandBrake-1.0.1.tar.bz2 | 12.01 | af4badcdf56465abc798e5e11fe0e437e23ea89bbee20798408980a34c4d5876 |
| HandBrakeCLI-1.0.1-win-i686.zip | 10.93 | 61b1c44aaeb2f76d44fa705f2ae8fc019ade0e9e92bc4235588bd652c5439013 |
| HandBrakeCLI-1.0.1-win-x86_64.zip | 11.67 | caf785506cbdf44996543c4df958869617d6744239a974f54861bc6e87e51171 |
| HandBrakeCLI-1.0.1.dmg | 10.05 | 045d884749480fbc8ed57a4ada7114a78d8352997eb391be09d69f770c73ab91 |


### Version (1.0.0)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-1.0.0-i686-Win_GUI.exe | 9.71 | 0a408219c0d86aa25ac895b95c8fe8009d1f6ca5b7c21d340b20db1f8e66817c |
| HandBrake-1.0.0-x86_64-Win_GUI.exe | 10.07 | 6a3381b383b2e318fdf94b82130c5c9df570d6266084ada1af48ef2d35b6de92 |
| HandBrake-1.0.0.dmg | 12.64 | be51aa13eed29d6426e87f0111c0de2bd408214af4ba1b5d45c910ae1c626a52 |
| HandBrake-1.0.0.tar.bz2 | 12.01 | 15fb4593c70d75621212e4499f018c3c93d7ce39f1083bf527d4616ded0044c5 |
| HandBrakeCLI-1.0.0-win-i686.zip | 10.93 | 0d8d7f27f8590453801f8fcfd54a08832bd85a5f70587ce14c76da160cc0ada2 |
| HandBrakeCLI-1.0.0-win-x86_64.zip | 11.67 | b0e6ef7b2174641c4087fc874d90dac836c42554c8ea72d79230098571c7f56d |
| HandBrakeCLI-1.0.0.dmg | 10.05 | 493cfd7d8e623242120a10ba976d28008cafc0424e864a5002f83a9e695bfe9b |

### Version (0.10.5)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.10.5-i686-Win_CLI.zip | 8.76 | 087dcf8be360ae68be112c1bb03b05c49359f44ed2206e0578e6254bf004a640 |
| HandBrake-0.10.5-i686-Win_GUI-1.exe | 14.8 | adf0ffbe277fe90b6a4c33deed149e59b04861c4ad2115aa9209279c7181ea10 |
| HandBrake-0.10.5-MacOSX.6_CLI_x86_64.dmg | 8.13 | 7f292422f4e13b59a936bb4e433a9248afaf5dd5f428e5928d54b0dee98a8786 |
| HandBrake-0.10.5-MacOSX.6_GUI_x86_64.dmg | 10.26 | a2f1cacfb508e5ebe2489c64fa15204f15578aaf5e7f8a5ae9ab1fdccde51222 |
| HandBrake-0.10.5-x86_64-Win_CLI.zip | 9.5 | 4bdcbd678f83163223b4dc8a959aead838ff6e01a3c67ef3319af3f06e1aeaaa |
| HandBrake-0.10.5-x86_64-Win_GUI-1.exe | 15.75 | c823c89acc4a3688eda9ccdd769147be61bcadbcbe08e35cb6212d322d38c584 |
| HandBrake-0.10.5.tar.bz2 | 9.97 | fb9230dd121b456f6829d1d25ac8bbf76e503b51c4efc70f0a7fd2bb8607e2f0 |

### Version (0.10.3)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.10.3-i686-Win_CLI.zip | 9.12 | 6f703f1af309fd5abd09738e08ee9f1c0686f26632c2abbc0f4f26f1b8ed5ec1 |
| HandBrake-0.10.3-i686-Win_GUI.exe | 15.4 | e992eb2558f2557afd2b46bb3be67d2e20d95b77a9ca2e7455065bedfae13550 |
| HandBrake-0.10.3-MacOSX.6_CLI_x86_64.dmg | 8.11 | 6b349d63fa947215c4032d556ab98748ccfb4471954cda114099696378e75507 |
| HandBrake-0.10.3-MacOSX.6_GUI_x86_64.dmg | 10.21 | 5bf327f6d42901668490338c32eab8cc2d4db3e09ea1cb9b8c44573ed8fb5dda |
| HandBrake-0.10.3-x86_64-Win_CLI.zip | 9.92 | 9bd695c7bbb15a0ce01c55735e3a6414360879624737ed7e4921ed4b0ac26c44 |
| HandBrake-0.10.3-x86_64-Win_GUI.exe | 16.45 | 3fe6f3b3004e733a1e7be2cd1243304eb1d91da805d3482799071c2b6aafa68a |
| HandBrake-0.10.3.tar.bz2 | 9.97 | 57144fa929382ba8dc0e32ccdb53b4c79f7baf83df0fc8a4c03eccba2d6aea87 |

### Version (0.10.2)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.10.2-i686-Win_CLI.zip | 9.05 | 4d81eadb15cf1522645d4870e77bb9fb62d0d30ab5205861907126dcd43dbb7a |
| HandBrake-0.10.2-i686-Win_GUI.exe | 15.26 | e9ee85392d724387b730caff027a4be4537357d451df685281e1bacedff3af0e |
| HandBrake-0.10.2-MacOSX.6_CLI_x86_64.dmg | 8 | 4531d5b09b10e7d04aa35edac0a9979b995355b61bfe4c604d87d4daf66a590c |
| HandBrake-0.10.2-MacOSX.6_GUI_x86_64.dmg | 10.1 | 9591cefbfcbe97ad4e039b456f82ea0e76035b5db9c9aa2ebca044fb171d4dd5 |
| HandBrake-0.10.2-x86_64-Win_CLI.zip | 9.75 | 2eb3ccc64fa28b44545007669ccb963fae59c9b0931324facbb03d46cecfc005 |
| HandBrake-0.10.2-x86_64-Win_GUI.exe | 16.19 | f5b6dfdf5bc39b426b54e37907d4debaeacccfcd62b84e7b0d15acd849a8648f |
| HandBrake-0.10.2.tar.bz2 | 9.96 | 4cc3828393b26a982dbe00febd700c5090d3443c1d45492e0b373e02da73c699 |

### Version (0.10.1)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.10.1-i686-Win_CLI.zip | 8.97 | 03931772bde4d315f8a956ac0cab27508f88b75b1ce32a7a94484dd9a67cde98 |
| HandBrake-0.10.1-i686-Win_GUI.exe | 15.11 | 3f970020ca94ec0a4c0ce54f97b2fe397fc610f3c5274d4970dbf09ec10e8cd4 |
| HandBrake-0.10.1-MacOSX.6_CLI_x86_64.dmg | 7.8 | 457eecaa9758b91772c29874be1bac549d1d6645f7cac09c23886b734fe0151f |
| HandBrake-0.10.1-MacOSX.6_GUI_x86_64.dmg | 9.94 | 7c6f231889433d932d3d483df8f4f90fab517386987376542176dd8d2d032bd2 |
| HandBrake-0.10.1-x86_64-Win_CLI.zip | 9.63 | f030a77723b953892a09f52f0fb5fb1d282c7ebe8a0f269b64911852c49f59f0 |
| HandBrake-0.10.1-x86_64-Win_GUI.exe | 15.98 | 44ae8961c7c3a7fc1e7a1f389255c7874d591b683e55af50af2c7eee9ff914d2 |
| HandBrake-0.10.1.tar.bz2 | 9.96 | 7ea42031fd4d5efd04903a9aae79c952c50fd43b6f7bf08fd1a93f6b358a23f5 |

### Version (0.10.0)

| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.10.0-i686-Win_CLI.zip | 8.96 | 09eb0dd5250c8f4598d7a44975d1808c0978f125f92a76267a8e5189203a4159 |
| HandBrake-0.10.0-i686-Win_GUI.exe | 15.09 | 8043fbe25778bceb89aa47de2789b0de6e6353e327379dbdb8f81f18905612d3 |
| HandBrake-0.10.0-MacOSX.6_CLI_x86_64.dmg | 7.79 | 84dcc20cffd2cbbe1d7804dbb8dfdb4ce7ce78b2f44ae25a998f18771a9c05f9 |
| HandBrake-0.10.0-MacOSX.6_GUI_x86_64.dmg | 9.92 | c26a1a37d03c977e0296f0198ce11bf74ee5da8aa410ea3b5eef6449e0aa3c9c |
| HandBrake-0.10.0-x86_64-Win_CLI.zip | 9.62 | 09373d38442f5d0789082a1e712ded1c15a9b508f17356438ba206f0c38a685f |
| HandBrake-0.10.0-x86_64-Win_GUI.exe | 15.95 | fc3467590a1f1c13820eb13efdeba42f392a2e19b11ff4e90ab97a863263d080 |
| HandBrake-0.10.0.tar.bz2 | 9.89 | a91042da3cc08454844f7c171ee2fde4f0ed08176407fc0328d5118227ed4114 |




### Version (0.9.9)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.9.9-1_i686-Win_GUI.exe | 13.24 | 0bed557edbd7af697d11404406924b5e3dc13f81de098a0c5bddd05a6574b33b |
| HandBrake-0.9.9-1_x86_64-Win_GUI.exe | 13.64 | 2efc0660481bda720696d9fbaf06b4325e58e904f8e38426b9186f9746ccba7d |
| HandBrake-0.9.9-i686-Win_CLI.zip | 7.72 | 57eaf45edaae72217c39b1227ea726d86f5a83b5e8d8ebc9176afb278c94a2ee |
| HandBrake-0.9.9-i686-Win_GUI.exe | 13.24 | a5377ac5d841c7e06c844a7be3d1d040783eeab0f79aecba2badb25816c12f67 |
| HandBrake-0.9.9-MacOSX.6_CLI_x86_64.dmg | 6.57 | 120d7d0a9af5d15813d05781cbbf2599e454b4400f0266db4fa1acd4f62d244e |
| HandBrake-0.9.9-MacOSX.6_GUI_x86_64.dmg | 8.65 | 050f9d0d3a126b25d24cb4971062d66f4f975317b6586f8c288795c17a0c05f9 |
| HandBrake-0.9.9-x86_64-Win_CLI.zip | 8.05 | b1bf4cb69fbf4ea2aaf865b61bec808fac4e2d78d6122723ea28ea69b2083294 |
| HandBrake-0.9.9-x86_64-Win_GUI.exe | 13.63 | 49e3b5a6bcf856fb0fb169f935fe0e96ca1a14a14f8cdd13d510405c8f485ff1 |
| HandBrake-0.9.9.tar.bz2 | 8.88 | a71dd774104cda00cfb51a813550351d638253791f2f419d04a66f3158a835b3 |



### Version (0.9.8)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.9.8-i686-Win_CLI.zip | 7.7 | 6dcaa5ea0a71410da87eef8f565369953eda594e7a54c157cfc25ca3c2e2a404 |
| HandBrake-0.9.8-i686-Win_GUI.exe | 6.58 | 1168c955ed08f7b4e96df07e28aaf9eecbc728b0f85cc0c75dcd054183c9b788 |
| HandBrake-0.9.8-MacOSX.6_CLI_x86_64.dmg | 6.51 | 30fb931dd9dc72612fbc4ab1bc75adf9d5996ab1597ae077ccf5aab76a3b6a86 |
| HandBrake-0.9.8-MacOSX.6_GUI_x86_64.dmg | 7.14 | 6c1d72d0d305542feb4e2986055a623783bcf77ce2281b2863ccbb8d41204373 |
| HandBrake-0.9.8-x86_64-Win_CLI.zip | 8.07 | c1044dd7deac4f328e06ce94345d22709e2f795e712174a6bc6b79ce698847d1 |
| HandBrake-0.9.8-x86_64-Win_GUI.exe | 6.88 | b8930ab7e03568186366789b577d6a6b1dc0b41c66167e041ee8e334d93ef451 |
| HandBrake-0.9.8.tar.bz2 | 3.01 | dba75a9ff772e419c01d75532c1bf0d7253e73d7ead184eee755cd4c133dc798 |



### Version (0.9.6)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.9.6-i686-Win_CLI.zip | 7.71 | 619c4c3dbf814c717d5c46bd77ff4e0d8952c93224e2e39341d87f8113fe0917 |
| HandBrake-0.9.6-i686-Win_GUI.exe | 6.58 | 9546fe76d2a0d0b46a3f113c9ab3852beed554de7571bd8d92b7e3220e346318 |
| HandBrake-0.9.6-MacOSX.6_CLI_x86_64.dmg | 6.51 | 79b7d27616164c55ee38d6cc0bae059412a2be0fbba5528cbef38aeb45120c73 |
| HandBrake-0.9.6-MacOSX.6_GUI_x86_64.dmg | 7.14 | a6a1b8a1eb1ab6cca944398c11d0ebdd4a810d960e26b2d953df2790934797b1 |
| HandBrake-0.9.6-x86_64-Win_CLI.zip | 8.07 | 157206a2efcef38d211271dd2ec8d827164725362896b395ae2fb75b95ecf652 |
| HandBrake-0.9.6-x86_64-Win_GUI.exe | 6.87 | b88fadec950e7ffc5e20ce91d43aa619cf07d5ff6983c8429e488e23b2cbb1ec |
| HandBrake-0.9.6.tar.bz2 | 3.08 | 8e7d3dd6d9eb10ba633bf0b6cabcc50a995699ec448f86cb9579c0d2fc7005f5 |
| HandBrake-cli-0.9.6-1.fc16.i686.rpm | 5.43 | 53d34c0eabfd2460453de02058c837b265b256f65792d36bb03170cfbdb62e69 |
| HandBrake-cli-0.9.6-1.fc16.x86_64.rpm | 5.55 | 01baaca0b95256e5c3f1a754402aed8cf30ae9911b8dbf0fb3437969b994232e |
| HandBrake-gui-0.9.6-1.fc16.i686.rpm | 5.67 | a0f1bf96dc6c3b7d9e03dbe39cd0a9b8c1b6aa433e0330bd0d8d012e8e54d332 |
| HandBrake-gui-0.9.6-1.fc16.x86_64.rpm | 5.82 | 14b29848f0f586ddf3a6cd5bcde93ed7fffe43d142484583de65807400375e54 |



### Version (0.9.5)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.9.5-1-Fedora15_CLI_i686.rpm | 4.9 | 9c5978e331dc5e69f5638f46a8744f5d3555234c35133321d43ca5d8d20a4de6 |
| HandBrake-0.9.5-1-Fedora15_CLI_x86_64.rpm | 5.04 | d4d8b8cbd0841781cb2cbd107faa66c3f066481fa3705e17b14874931dc70c2c |
| HandBrake-0.9.5-1-Fedora15_GUI_i686.rpm | 5.13 | 660b6cdca8d6aacdae745ce8b01be351c27ae09c9c3e6d7217a0bc8f38219a87 |
| HandBrake-0.9.5-1-Fedora15_GUI_x86_64.rpm | 5.28 | f8a1fd59a66e63f12d8f96bd3772164e9bc22c7a6dfde38dfade398ce4c627c2 |
| HandBrake-0.9.5-Fedora_CLI_i686.rpm | 4.85 | 21cbfb7c939439271a0b9784d5fb0c668535ad03ab0dac5b64a9f159108cde18 |
| HandBrake-0.9.5-Fedora_CLI_x86_64.rpm | 5.17 | 5e3c921f542f93d415268f8086e3796d70ecb3f7b72707e465427c29b16ea9be |
| HandBrake-0.9.5-Fedora_GUI_i686.rpm | 5.08 | fae71f34e611d1fc550d47ac9d5f61a71a71750ba0e26d0ad2de184de04dd816 |
| HandBrake-0.9.5-Fedora_GUI_x86_64.rpm | 5.42 | 543cb00e14c8d92214605441afae5c5a3100f2b8ff8bc45a9920929dc234268e |
| HandBrake-0.9.5-MacOSX.5_CLI_i386.dmg | 6.02 | a72809e3c5ed7e38cc0dca710fd0d0dbe06d155b117a234127f96547bd7b3214 |
| HandBrake-0.9.5-MacOSX.5_CLI_x86_64.dmg | 6.16 | 9467baa21095630179e72d96d918713339541c584f9ff5bd5dd84acd7ba6deb4 |
| HandBrake-0.9.5-MacOSX.5_GUI_i386.dmg | 6.56 | ea1492b947a80fc5637973e3f9f38381a1fb8db5ef17d14f23a8612345a92292 |
| HandBrake-0.9.5-MacOSX.5_GUI_x86_64.dmg | 6.77 | fc2c2443091976270d271100f00c3b8218046fc301fdafe2a14d1ca86a37c55e |
| HandBrake-0.9.5-Win_CLI.zip | 6.94 | 60d5a05935df842c036063471773b38636178d0bec6d18eb7b238982fa5c07c5 |
| HandBrake-0.9.5-Win_GUI.exe | 5.74 | 2a20efe700033ede96b84edb58fd6c8e9c9baa844d546b600ec2474d98132238 |
| HandBrake-0.9.5.tar.bz2 | 2.49 | 3a9a89fee6bcaf9677107381a10fc53109630b0a5a201a7d63fd62ae28c9b25b |



### Version (0.9.4)
| File | Size | SHA256 |
| ---| ---| ---|
| HandBrake-0.9.4-Fedora_CLI_i686.rpm | 3.98 | 2b5cd42b9e4d179511f6df79d73b487e797c54fc99d2ab2669bfbec33b6f72ed |
| HandBrake-0.9.4-Fedora_CLI_x86_64.rpm | 4.25 | e66356e3c00ccfa9917b863f65ec00ba5f94356f3c2f186049eb43de8a918fb4 |
| HandBrake-0.9.4-Fedora_GUI_i686.rpm | 4.2 | c0af7645f3540d5960b1a9a3404066c2f3569931ea21b74a0bcbc19ea0b41697 |
| HandBrake-0.9.4-Fedora_GUI_x86_64.rpm | 4.48 | 7fe4febd755b1c8adf0bcfe3eed490a11c263798e61b3f280782dc236edcafa8 |
| HandBrake-0.9.4-MacOSX.5_CLI_i386.dmg | 4.89 | 00a2148e17e695c5466864833646449a22192c7710b1a2b716ea34980140e3ed |
| HandBrake-0.9.4-MacOSX.5_CLI_ppc.dmg | 4.53 | 5672560e82871bc134a1d23d4d0cd665392a10a869e6be4c371ff67f77704a7c |
| HandBrake-0.9.4-MacOSX.5_CLI_x86_64.dmg | 4.94 | 42d643efaa8fe7fbab3173a344165872958891fb1c4a780fe60d35afd33a36a3 |
| HandBrake-0.9.4-MacOSX.5_GUI_i386.dmg | 5.42 | 3f2c956beacff45ff899f33eb15f58dee4f2d88c3155c74ac10da4c65778bf81 |
| HandBrake-0.9.4-MacOSX.5_GUI_ppc.dmg | 5.04 | ac9464c50a1832144fab8a8e4f0b38e41909b3d1d5d7a150201e9980ee02578d |
| HandBrake-0.9.4-MacOSX.5_GUI_x86_64.dmg | 5.54 | c189ab5907311b67d177ad50d084a0dd5b986f95bb1945160df0aa4ed7ede1c4 |
| HandBrake-0.9.4-Ubuntu_CLI_i686.deb | 4.84 | 93adff8279ab4f28f770417ec5aa431e0cf98546a33572da9f3c52201ee0f82e |
| HandBrake-0.9.4-Ubuntu_CLI_x86_64.deb | 5.18 | f15ebcfae44bcce89bd065db79ce55c2c7ce74e3335868a5881959e5bcbe5189 |
| HandBrake-0.9.4-Ubuntu_GUI_i686.deb | 5.06 | 9c92f02b618e00b3a84d24d564c6f8f43344f06217bde1adffde090f9eef22cb |
| HandBrake-0.9.4-Ubuntu_GUI_x86_64.deb | 5.4 | b82fc38d3e2409fd966ce081caba9f1e42f2a1d7d5c681e49358e95a47738b2e |
| HandBrake-0.9.4-Win_CLI.zip | 5.61 | f365d6ce8003de6dbb60e18cf36ff3e7e35b57ce4d15853f8a1383f9721a8c98 |
| HandBrake-0.9.4-Win_GUI.exe | 4.66 | 994f02c5de5c1ddbaf7eb042a7fdf395db2cdeb1cf2ba1974d02ef1bcde7e773 |
| HandBrake-0.9.4.tar.bz2 | 1.7 | 706b03db4e39446dc47eee2eee298d4aaa3ebd925130e8a84fdc903f231300ee |

