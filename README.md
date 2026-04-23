# Repolex Knowledge Graph of near/nearcore

RDF knowledge graph data for [near/nearcore](https://github.com/near/nearcore), parsed by [repolex](https://repolex.ai).

> **Note**: This data is experimental and subject to change without notice.

## How to use this data

The easiest way to get started is to install the [lexq](https://github.com/repolex-ai/lexq) query tool using [uv](https://docs.astral.sh/uv/getting-started/installation/).

If you have uv installed, just copy/paste this into your terminal:

```bash
uv tool install git+https://github.com/repolex-ai/lexq
```

This installs lexq onto your system, in your user context. Verify the install:

```bash
lexq --help
```

**lexq is designed to be used primarily by LLMs in a terminal.** Start up your favorite LLM and ask it to use the lexq tool. It's that easy!

To load this repo's data:

```bash
lexq download near/nearcore
```

This will automatically download essential data files from the last parsed commit. Consult `lexq --moreinfo` for other options, including downloading multiple commits, blobs, etc.

## Data structure

All data is stored as gzip-compressed [N-Quads](https://www.w3.org/TR/n-quads/) (`.nq.gz`), a standard RDF format that can be loaded into any triplestore or graph database.

```
.
├── aggregate
│   ├── ast
│   │   └── 89762c7d82ef2f6dfeb6cdc6b7d113d9df9c4c92
│   │       └── chunk-001.nq.gz
│   ├── lsp
│   │   └── 89762c7d82ef2f6dfeb6cdc6b7d113d9df9c4c92.nq.gz
│   └── repolex
│       └── 89762c7d82ef2f6dfeb6cdc6b7d113d9df9c4c92
│           └── chunk-001.nq.gz
└── blob
    ├── 027c5c983f1de26fddf91f228dae36dcd8bfec26.nq.gz
    ├── 0404508274c632f8d7a9098527d216fb8bc61262.nq.gz
    ├── 040ea9a88a8852dbc730d2a75a58274ceec73c50.nq.gz
    ├── 05537cf1ca762f8ee3ece7a074b8f731a8254586.nq.gz
    ├── 05ccd54f77ce6ea7274fddc5b8241b485c2363e1.nq.gz
    ├── 06371f2579c50ee24ed3c5029286ba2fd9c0e238.nq.gz
    ├── 06b63720b003a53364c7478faa794b12832cb37f.nq.gz
    ├── 07ff3c5246665c83605d4ac18ac045497dfa3aaa.nq.gz
    ├── 085afd389675faa690a02c158c8f0584921e834b.nq.gz
    ├── 085fbcd0d766f6c18220f0d003ae37bfe6faf835.nq.gz
    ├── 087b11fc2991091631e0bd66d3fc6f8064f88a37.nq.gz
    ├── 12416c55961fc15650d282b683406c3a9d6bc60b.nq.gz
    ├── 138a92d99a63a9c3cfb37ac18ed802eccf539c71.nq.gz
    ├── 139a869e45c29a5b11741ab84cf9d1d5f2f42c35.nq.gz
    ├── 13ab1ae4b32132ab63694e9e0eb35cb130e15f3e.nq.gz
    ├── 14383fbd9a44f7bc2e9531da797ce429cc1d23fe.nq.gz
    ├── 1459cbdc27b754bc0730b0e2987649e6d9054668.nq.gz
    ├── 155a0b806f5e6f90fd7427d8ca528f141f77b19a.nq.gz
    ├── 15f33af91bccaa60bad5c363d7709e57abdf18ca.nq.gz
    ├── 1610e419792dcf8d427575ddade290e1c87cedd0.nq.gz
    ├── 180a8fbed8246a7743dc9926f6ae177070955821.nq.gz
    ├── 1cb6309000f221ddc76aa22d98fa72d9daeb9e0f.nq.gz
    ├── 1d090c6d1ec18f9423cf1e5af6dcf9cec4d2aeb5.nq.gz
    ├── 1f3f428625780ecc1ba17be98bd31feb7f750e6d.nq.gz
    ├── 1f496f08cdad425fa7e593c4014e3528767cbd50.nq.gz
    ├── 225bdc82bfd42a4245cc7d0291e147bd50ecd4a3.nq.gz
    ├── 24ef9296d95016c7b2c823a3e38374a7c181a57a.nq.gz
    ├── 25c48c2ed0e6f50761363a3617d9aa21e78a47e7.nq.gz
    ├── 26e9bfa71ba3799f85773438c2c039529a74693a.nq.gz
    ├── 28c4693ed4b68e1329d5cd3a78c5548b6f25aaf1.nq.gz
    ├── 294e4a536fa5c3ba51dc74248c6abb23a9063a91.nq.gz
    ├── 2c2944bf3899a66ae691662c3fc89967f56c5d25.nq.gz
    ├── 2c645d852a18ffe90d4629aa87bd9be54cba4739.nq.gz
    ├── 2f7dd87b72d09d8d02f5903215bfe30b6b6931fb.nq.gz
    ├── 2fe374f413c899ddae0b04e6670d04998bea3614.nq.gz
    ├── 3060793c60bf8b047555dd673588e5d69b78ff32.nq.gz
    ├── 307b8e3e5debc2bd6bc5538f6145b6074c27a856.nq.gz
    ├── 309faa2926185ca663c224c46fea10df4165db79.nq.gz
    ├── 31bd48f738c624e80cee275dd2ba30905de3b689.nq.gz
    ├── 345dd94f3d0e13ba91c6b2ac8d03926f425d8886.nq.gz
    ├── 36e835f087a31ee4256f43435e6fbd34290407bf.nq.gz
    ├── 37aedbe3c258567b3399d9c4875d1bb2b8d0dc22.nq.gz
    ├── 37b5930cfda1779204b860ad11f530ac9587a968.nq.gz
    ├── 3929891d6d3cd866021711b4c4f2135ebb5e2ada.nq.gz
    ├── 3a9d39c58421fc4b346f2912a77aaeee4bad3362.nq.gz
    ├── 3d297126183a1773e4d02a43ff7f838def880e59.nq.gz
    ├── 3d446efdd12e0c3625bf96b86b2472f22371d453.nq.gz
    ├── 3d722407d2deb26545dcf641e832470e49030774.nq.gz
    ├── 3f43d2e8eb9f639a7b38e9d03dc3f18065bb5a65.nq.gz
    ├── 3f572116af5c8f9ea1b13bf07a6112a227e6c66c.nq.gz
    ├── 4077e5f877c7cebf2fbb4893c0865c9c8728c094.nq.gz
    ├── 41e9deb98a15fcda98c3a7dc1c7802edce12bc71.nq.gz
    ├── 42246369e5439b32f4adeefa794a80d2be0e1c3e.nq.gz
    ├── 4228247e604eab465fd9cfa05444480838fa0ef1.nq.gz
    ├── 4343bb41ded5759c4bdde51cb97ca2d3e319ae63.nq.gz
    ├── 45f0960d9d1f29a5d2d56f49ac94f655344063ae.nq.gz
    ├── 4743def50e32908a54a1ab6e34121406a7011fab.nq.gz
    ├── 47bbe54b892ff9f0a729c031f117be84e095afa0.nq.gz
    ├── 48893fbb405b3e69bac9c600a28ab44da3114ab7.nq.gz
    ├── 48c97c94ad8eb12e0e56d42221108287ee7fb3f9.nq.gz
    ├── 48dbf064b4580ad191490e946f6f9a6b2799c741.nq.gz
    ├── 492c1b27395811ec495aacfb064b50f50be59d01.nq.gz
    ├── 4a93f4fa6cf88972e85c83e41308111390f6e8d6.nq.gz
    ├── 4bea6fadf2e0e9736abacb11c0848ffc376d3b04.nq.gz
    ├── 4d5d1398e920c598499d408e7b12c441fe26218f.nq.gz
    ├── 4dd9d892b7e41e80eb10e14178c8b3ed7ae015f0.nq.gz
    ├── 4ec41d3e99919d85cdf67fb0b94c586f77348dc5.nq.gz
    ├── 4edd85ab2a35f37afe248272bc581fb37f2996f3.nq.gz
    ├── 4fe57cc923969183b2112285629d525b5026db28.nq.gz
    ├── 51f3436e7033eb29dae091890e8aa7e518bbdd8a.nq.gz
    ├── 52096b3818d11c95c822a250832a7dd17cbe8f67.nq.gz
    ├── 5403d4342ded19e59c307d2f972843fe1d55cc77.nq.gz
    ├── 55fc5a58e3bc22dd10374f5992e34ce678ad4512.nq.gz
    ├── 5607535e8458305dc03836926d43c00ef07acc3c.nq.gz
    ├── 5879a140ecc643823e71d13f01d6b43db87f1048.nq.gz
    ├── 594159e5fb04952e7e5a4758548ce155aa888a26.nq.gz
    ├── 5976d9a81b579b66eb4f38779fc00017fb3d5fd2.nq.gz
    ├── 5a108b354e27ea098051fccd5624d430516c0b40.nq.gz
    ├── 5b2ff6f116642e2227bd74616fe3616dfdba4013.nq.gz
    ├── 5c83940ee0c29ea4cedc832c6b36e00a7781e184.nq.gz
    ├── 6063513171f535a4fe82235dd93e027425e9b5ac.nq.gz
    ├── 60b2e14a371b35a770429bcd967b69976fa62177.nq.gz
    ├── 6130aba0ad26ca2f4668e70205bf14bd6bfe3e93.nq.gz
    ├── 636a611c14cc8ea2ccc9dc934c89f9f0f8c067f8.nq.gz
    ├── 637670af6e207e6b5509c4db8dc8493cd626448d.nq.gz
    ├── 670cbb34d16877d2faa05389639340429c28c886.nq.gz
    ├── 69c317a80f7783e4038a20315b34f5cd6f8e9cbf.nq.gz
    ├── 6af29948f9b1b362a89e2fcbaeccf1b6ce4599ae.nq.gz
    ├── 6c9d255114575d86946c82268ab5ab1754e137bc.nq.gz
    ├── 6cb10e4300fda0afabd9b717952cab4f8f9ee3bb.nq.gz
    ├── 6d26dd032f0ed109c6c80341f10253ee277a4979.nq.gz
    ├── 6d41ff5ff30726ca8692e82f031a7767369d36af.nq.gz
    ├── 6e4c919700886e40d836ce01edaffe85b08fe385.nq.gz
    ├── 6edfb3d5a5b5bf444e701862566c6b868d9e7bfe.nq.gz
    ├── 6f1864c1be8414c89562d0fba31fa772f0bdb640.nq.gz
    ├── 6f306d39f6f7540edaabaad4bffc1db006200c2b.nq.gz
    ├── 72ef523aa37eca43eef97d477dde5acc16d87bbe.nq.gz
    ├── 74849d4492f897916e8f4e3630da52eeac545b8b.nq.gz
    ├── 755440e40618fb7259d326496f71109bb8123987.nq.gz
    ├── 76016c5a46b13c0ddd91abb9eeae65c9be2d9d2b.nq.gz
    ├── 764604bcb63256b3af5ea40540751a8b9b009e8b.nq.gz
    ├── 789d597c9de8f09f221e6aa5991c97896beb0e22.nq.gz
    ├── 7b78162f3d224e43b27aa68555b7e1a47725e335.nq.gz
    ├── 7ba8726c2b0c0261647414e71c1f49a213d39630.nq.gz
    ├── 7bcd069e7be08cae4898198b21e8ee6017253fa4.nq.gz
    ├── 7c4f18d6ec42d4e77cf266b733e5fa0bc0bdd576.nq.gz
    ├── 7ea0077d6f19621ccdc3d3561764b98d1370a104.nq.gz
    ├── 81d5f8e41ac0c6326f9e47694ff5ed6f7b688a36.nq.gz
    ├── 84028e014ca353b915425fb09439d5d2b3c4f19b.nq.gz
    ├── 846527094ecb193d59a84f9c5dd4588d8a8fe551.nq.gz
    ├── 849ddff3b7ec917b5f4563e9a6d3ea63ea512a70.nq.gz
    ├── 84d1729e0ed02e80e86ec9ce30038bb3b67bbede.nq.gz
    ├── 85f42a9bb12d831e8b6c6b4e8013049fae961ee7.nq.gz
    ├── 87a4810fd3c2415dd9ec0a627161dec50a766269.nq.gz
    ├── 87cff4de8e7dfb25378c14d08d83de74df627538.nq.gz
    ├── 889a6935da763f6a6b8cd4ead8dd823d0bc97b5f.nq.gz
    ├── 896e5861dabba032f8d00dd31f546b9ef08f7c7b.nq.gz
    ├── 8abd3ad6a340172703b1da809423b7cfd46694e8.nq.gz
    ├── 8bbf02d224a99bfcb97e30243ed75c53f650ade1.nq.gz
    ├── 8bc7cb2dc4d96465336ba7914c4889a96d9c336e.nq.gz
    ├── 8d7c3d226d856709c5990bfe0ab0fe4c6cced258.nq.gz
    ├── 9079efae81c428aadc3c9d93ca6d2d27fe884f86.nq.gz
    ├── 90f0d79dda91d9e87c502a40d3496f2d4fc85d23.nq.gz
    ├── 91142073fcb3f9c2fbfd0f32cb1b1330b93f73d9.nq.gz
    ├── 9209ef5bfd4b97ad8e60f8b0a845db305b9a8094.nq.gz
    ├── 923eb2b8c12ecc35b18afa319ab9403c42ce4161.nq.gz
    ├── 92aba657ab2d7f1a919a9fead3e61c88249c4ee2.nq.gz
    ├── 93748680343f5f576943fb1fe36191627a959d05.nq.gz
    ├── 93f406e057df49c99ebb3f9f1ece46713a0ec0d8.nq.gz
    ├── 9455194ff937779a6a3def4c462257e90727d228.nq.gz
    ├── 94f8ffd42ec542cef730259c5e0777c5d411e3ba.nq.gz
    ├── 9604821ed104940b4dcd673ddcf204c0c8d8a96d.nq.gz
    ├── 967bd72384d2cdfea36b4482e12cd0f2f9461771.nq.gz
    ├── 988a55310bf47cd75b6172917e995e55eeddf9d1.nq.gz
    ├── 99cb5fc3ce5fd07134c3ce126f5792f96562912a.nq.gz
    ├── 9b793d04c70426aecb473721723b27e20619d85c.nq.gz
    ├── 9cd1a433bba750f5053a64e1dd295eadd4dae9bd.nq.gz
    ├── 9d167c7a78bc81a07f6bbb17e4a0b5208731d5d2.nq.gz
    ├── 9d43e32eedda7374f1a75d37b5f2aa81bf426cd9.nq.gz
    ├── 9ea942be9514e24ed9165b3e295864f95b3f3deb.nq.gz
    ├── 9ee41e384ac7dca4b41d5cbb1ab0ac163c6dec0a.nq.gz
    ├── 9f18653f8283df9da7e249f0055e20930d0e9b78.nq.gz
    ├── 9fd615796a7e4161af7a442e0c1256029aa3d849.nq.gz
    ├── a001e0fe328c13536b320ff0f1c395a7ad31e010.nq.gz
    ├── a149907a0246ea7340ebb58ce7e91f6bc246c740.nq.gz
    ├── a1b30f135c9156ef8577dff43ed988ebc30ed862.nq.gz
    ├── a2b327716bf29cff66139f5d45cf19d5e389f6db.nq.gz
    ├── a420497ca0118ea8caee1666c54f299bfdf81a65.nq.gz
    ├── a43fd160ec258dad2ddcb47c0d6b338f84647422.nq.gz
    ├── a460c62d80234d1acf36899a33080684df60570b.nq.gz
    ├── a48b42483f5da2384696fc6ed43ba36bbc9a919e.nq.gz
    ├── a4b1c79286bd6aecf190b412dcdd274ad37112e0.nq.gz
    ├── a4db6981326752d9443fbf7c8881f2bd4da0916a.nq.gz
    ├── a6691f8f3849960bb42926a5813baa21ea461328.nq.gz
    ├── a75a517ef6e2ea7e224ccf35ee45c22b55ccbf47.nq.gz
    ├── a7d97557f1374ee65c3b72f57134778ebc8756c2.nq.gz
    ├── a86df3d5e40946f774662a3b948172a8aea77a4d.nq.gz
    ├── aab0aa0528214be110e7ca274d322e03fe78963d.nq.gz
    ├── ac2e5cf1300de7c9fc2eeeeb190638ca7cb2912c.nq.gz
    ├── ad9490e6ac8d1e7f4c33820f9cb8bfe95adbc4c3.nq.gz
    ├── ada99e308c4e40e16bfbb1e862fcccab5245a120.nq.gz
    ├── af602faff5c9cf7802fa65f6c4d2d9709e604ed2.nq.gz
    ├── b19c7a24ecf9cf40ed97cdc3166d8cccdb7d5ca9.nq.gz
    ├── b2661a394f89bb213788679377d5585a93f81496.nq.gz
    ├── b3557340dd150a7ee93b867db726070cb8d4f45f.nq.gz
    ├── b36383a61027f0875a3cb103edc8f2a4528a3289.nq.gz
    ├── b39203fd9a8133a7bad9af3b3b3df92eee0d97fd.nq.gz
    ├── b5c21b8613e7673f72a4cf41bf9e1e2b3abce80c.nq.gz
    ├── b7d3ab446b2684cfcb42a75a905be2bd43b6cade.nq.gz
    ├── b7e478982ccf9ab1963c74e1084dfccb6e42c583.nq.gz
    ├── b91d1b5b688740f8c57d65b2da7c44ff26a6b20d.nq.gz
    ├── b9f402f64288e52629c4469246fdee2a4330cebc.nq.gz
    ├── bac6209b74e088ed5e17625b71f92a0bdc61ba23.nq.gz
    ├── bba94315cc15fa4ce834b3cddc8334de71885190.nq.gz
    ├── bbc49bdbc14682ac0f5aebc705d8a7975b3a9d74.nq.gz
    ├── bcd828c4db73408ea9585e28e89094acbfa99e84.nq.gz
    ├── be05d5738d42cf8c97886afa7dff4145475d3d28.nq.gz
    ├── bfaa46fbe936fd06774e675550eb8909215d879c.nq.gz
    ├── c1a68c387d6764be1fdd68399a5f50b5dc5e46d1.nq.gz
    ├── c3e27365f03f69e80543d7eb34aab8b6709a584d.nq.gz
    ├── c52340e43817bb7e6344f7be2914830b76b29188.nq.gz
    ├── c550dfd3826c6104fadcbff09b160b15812e96c3.nq.gz
    ├── c5f406cad4e56c08ddd50c3029ce1f2b6de8d043.nq.gz
    ├── c65af32213481ba8888897017822291e2396a817.nq.gz
    ├── c76b0d8b032e2e2941dbe855873a2f1ff1d32cf6.nq.gz
    ├── c796b7ef5a428a8597ccae9e913397d21e659d05.nq.gz
    ├── c7fba790c2c32eee7d50879134f19ddad859f1da.nq.gz
    ├── c8b67a39188c14495e9a88f4a899bdc7b9dfcf4f.nq.gz
    ├── ca2fc255dbdd4665a8e71f3ccdd3663e1ec15249.nq.gz
    ├── cb1d72f10f8e4a16a57a858465c781de979f1964.nq.gz
    ├── cc3d3d6711803e6cc76c6342596c1cf260061556.nq.gz
    ├── cc943ae65fd183faab5fcd813533349f0f1263e5.nq.gz
    ├── ccc71ea0542c62ac84832c0d9456072b221b8916.nq.gz
    ├── cd183dd0e975be33cdd85c280db003620a5f4a03.nq.gz
    ├── cded460479a5fa230fd850dd6cf30e138e38883a.nq.gz
    ├── cf5b38a5af7d8d318fbb5683b273b2e44a4d2b3a.nq.gz
    └── cf66009bc986696fd86a9c684fb837653bacf95c.nq.gz

8 directories, 200 files
```

| Directory | What it contains |
|-----------|-----------------|
| `blob/` | Per-file AST graphs, content-addressed by git blob SHA. Each file in the source repo gets its own graph. |
| `aggregate/ast/` | Combined AST graph per parsed commit. Merges all blob graphs for a snapshot of the entire codebase at that point. |
| `aggregate/lsp/` | Language Server Protocol enrichment: resolved symbols, definitions, references, and type information. |
| `aggregate/dataflow/` | Interprocedural data flow edges between functions and modules. |
| `aggregate/repolex/` | Combined graph (AST + LSP + dataflow) per commit. |
| `commit/` | Git commit metadata (author, date, message, parent links). |
| `branch/` | Branch metadata. |
| `tag/` | Tag metadata. |
| `filetree/` | File tree snapshots per commit (which files existed and their blob SHAs). |

## Source repository

[near/nearcore](https://github.com/near/nearcore)

---
*Parsed on 2026-04-23 by [repolex](https://repolex.ai)*
