# Payflow Mandate Beacon — Sepolia deployment

Live `MandateAnchor` on Sepolia for the BLI Legal Tech Hackathon 2 submission. Each row below is
one real on-chain anchor. Updated by `scripts/beacon/anchor-mandate.mjs`, which is driven by a
cron so this file still refreshes during judging — the single most-decisive playbook move for
this hackathon.

## Deployment

| | |
|---|---|
| Contract | [`0x7A4C3c92cbf3cd3442B55bcFacdBdECfDF6a2504`](https://sepolia.etherscan.io/address/0x7A4C3c92cbf3cd3442B55bcFacdBdECfDF6a2504) |
| Network | Sepolia (chainId 11155111) |
| Deployer | [`0xC58A7717fdf1Bc40dFb63b02ab54D6CF6c8F7093`](https://sepolia.etherscan.io/address/0xC58A7717fdf1Bc40dFb63b02ab54D6CF6c8F7093) |
| CBN SLA window | 86 400 s (CBN Consumer Protection Regulation 2019 — 24 hours) |
| Deploy tx | [`0x5827375b…9056bd7105`](https://sepolia.etherscan.io/tx/0x5827375bc9fb699bd284d965162661afef4be6f2c8a21f474cdaee9056bd7105) |
| Allowlist bank tx | [`0x54df67ae…6642a304a`](https://sepolia.etherscan.io/tx/0x54df67ae298bcdf0847bb24097dd1a0cedff42d9e8e38a42f213fe92642a304a) |
| First anchored at | 2026-10-06T21:45 UTC |
| Branch | [`hackathon/bli-mandate-beacon`](https://github.com/KaJota-inc/kajota-zama/tree/hackathon/bli-mandate-beacon) |

The deployer is temporarily allowlisted as the posting bank for the Sepolia seed runner. In
production the posting account is a switch (Remita, Interswitch, NIBSS), per
[`pilot/switch_tier_pitch.md`](https://github.com/KaJota-inc/payflow/blob/main/pilot/switch_tier_pitch.md)
in the Payflow repo.

## Anchors

Each row is one `postMandate` call. The `commitment` is the on-chain
`MandateAnchor.mandateCommitment(mandateId)` output and reproduces byte-for-byte off-chain via
`payflow.mandate.mandate_commitment()` (Payflow commit
[`52f23e0`](https://github.com/KaJota-inc/payflow/commit/52f23e0f),
3 fixtures round-trip-verified).

| # | Tick | Block | Mandate id | Commitment | Event | Tx |
|---|---|---|---|---|---|---|
| 1 | 5971077 | 11858585 | `0x45ef3ea0…cfc9da58` | `0xac0efc0c…43c6450b` | Posted |  [tx](https://sepolia.etherscan.io/tx/0xe1829bba1f3d1ca41722415325082f579dcacc462b7d4ca8f23e9562f7bf628b) |
| 2 | 5971080 | 11858660 | `0xed878ab7…070a4758` | `0x3fd6be26…82be3a2a` | Posted |  [tx](https://sepolia.etherscan.io/tx/0x83bda60c83479a2f9eb3d22285d1465777253ab85b1ec1a120d8d1c5616142e3) |
| 3 | 5973391 | 11916297 | `0xbd10975d…d064ea61` | `0xb2ddd215…1d559ce3` | Posted |  [tx](https://sepolia.etherscan.io/tx/0xd5adf60236265bb75af0392547da81ba39d0bc7265f6b997af4ca5937e32aa07) |
| 4 | 5973456 | 11917926 | `0xdd73d3fb…8f65730c` | `0xfc9f1fb1…c4cead54` | Posted |  [tx](https://sepolia.etherscan.io/tx/0xeb1f180cea92bad145dce997ceb56e1c497f1db0c28fde735062cea90c2c044c) |
| 5 | 5973542 | 11920050 | `0x49ecb7e0…03231b43` | `0xdc6f079d…486fbe96` | Posted |  [tx](https://sepolia.etherscan.io/tx/0x9f47a6f2dcf86b2ab8c17a7da52acb838fd4ee7df0c392d5e8dcb7a3d75110fa) |
| 6 | 5973608 | 11921687 | `0xaae32d18…3654d5e3` | `0xd3ba7bd3…69796269` | Posted |  [tx](https://sepolia.etherscan.io/tx/0x55269afe5c02ff9744ac16e94dab5e8bd8fa21b3920709184920d4ad89410d71) |
| 7 | 5973638 | 11922427 | `0x45ef3ea0…cfc9da58` | `0xac0efc0c…43c6450b` | SLABreached (→ #1) | [tx](https://sepolia.etherscan.io/tx/0xb4ca5e4a35f41e691f97afb8db09de4b9a9bf5a0ecd1e2c0a7398dd02bf296a4) |
| 8 | 5973638 | 11922428 | `0xaae32d18…3654d5e3` | `0xd3ba7bd3…69796269` | Settled (→ #6) | [tx](https://sepolia.etherscan.io/tx/0x28809ef3dc8e3345e62fd0ac3658537b6d2cff1fcd8c9b5003eb77d55f60668a) |
| 9 | 5973638 | 11922429 | `0x5d754a48…df354b36` | `0x955b4e63…9d69b454` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0xd9e00b2507350d1396da55d1845bd74b65074fb4a50ed64c2de6bb147d7cf0f0) |
| 10 | 5973638 | 11922430 | `0xc4f7606f…470db63f` | `0x6b5cf1da…2dbf41bb` | Posted | [tx](https://sepolia.etherscan.io/tx/0x2d7e341137a0551e55bafad5b186f2746fadd32946b7ea56b91a5b0e20464c52) |
| 11 | 5973661 | 11922999 | `0xd38b1bc6…ca388eba` | `0x002445ab…74d80f4b` | Posted | [tx](https://sepolia.etherscan.io/tx/0x95f8b8c11825ceda06cb12643bb87dcf1bb8c990f8c1d7353897966fff6bbd42) |
| 12 | 5973744 | 11924937 | `0xb6045d91…724509bc` | `0x426bccf2…f37dfbcd` | Posted | [tx](https://sepolia.etherscan.io/tx/0x424e6bae68dda1039ee34051439d1ba60e2346e9078beddb74f200df29425a5a) |
| 13 | 5973829 | 11926950 | `0xb6045d91…724509bc` | `0x426bccf2…f37dfbcd` | Settled (→ #12) | [tx](https://sepolia.etherscan.io/tx/0x8be9930fc3f86f5eb23b85fc1de080f766fbd8eba74f0a6952fc73ffa9b3bbbc) |
| 14 | 5973892 | 11928460 | `0xfb99f411…b57d96f0` | `0xa7be00f1…90b85aea` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x43bf8026c493fd171b736d519f9653ecf4bb66691b6c9cd4d3ff4317859ae5bc) |
| 15 | 5973945 | 11929698 | `0xed878ab7…070a4758` | `0x3fd6be26…82be3a2a` | SLABreached (→ #2) | [tx](https://sepolia.etherscan.io/tx/0x2fa548cea8ac8a7681e1c6cf6e40a5beaaaf9bec788435f9fd89c87a56d4db11) |
| 16 | 5974030 | 11931722 | `0x2a265746…63968d50` | `0x1672ecc3…94489789` | Posted | [tx](https://sepolia.etherscan.io/tx/0x8f6c439c43953d78528801552fc8056d78ee276218f3bf86cd922bdafd0cdbfd) |
| 17 | 5974109 | 11933573 | `0x2a265746…63968d50` | `0x1672ecc3…94489789` | Settled (→ #16) | [tx](https://sepolia.etherscan.io/tx/0xe208d782b1797af0e921c83fe33e9271750fe736bf10d3aad44a7e74527ee081) |
| 18 | 5974167 | 11934951 | `0x6e3ea994…cd98f537` | `0x18725723…79685810` | Posted | [tx](https://sepolia.etherscan.io/tx/0xde441c9de6c3891c8b333e9756952e320f3d998e456a437326610c7357a4cade) |
| 19 | 5974228 | 11936374 | `0xc1ba6e2b…deafc2bc` | `0x0645f3ce…b38337c9` | Posted | [tx](https://sepolia.etherscan.io/tx/0x17406c334aebcf3b07956db3af1221af38f34e49135699c5d01b15f59f8664d6) |
| 20 | 5974319 | 11938556 | `0x8bc528b0…bf7c7b64` | `0x236c4a71…8d4d5020` | Posted | [tx](https://sepolia.etherscan.io/tx/0x59554862163e5302e2af1625c7ecde1468827c5aaf40e5c0b274f72109bdcaf1) |
| 21 | 5974400 | 11940558 | `0xa817464f…2f0ba02e` | `0x0001bb66…ffbf31c4` | Posted | [tx](https://sepolia.etherscan.io/tx/0x547e82571919d2c1d8d344582f8d7f22aac0a032d6aa769605635e3b098aeef2) |
| 22 | 5974460 | 11942028 | `0xa817464f…2f0ba02e` | `0x0001bb66…ffbf31c4` | Settled (→ #21) | [tx](https://sepolia.etherscan.io/tx/0x2234fab5402c1e4ab86c8b5636b93ec4f87ca2d3a98851a4e03f8f65c0f4f190) |
| 23 | 5974516 | 11943421 | `0xd4b89729…2f50793e` | `0xc7d73c06…e44fb633` | Posted | [tx](https://sepolia.etherscan.io/tx/0x92c459c5cf69df6359f4c0825de64e4793744a060c8bb056594a85fece278894) |
| 24 | 5974609 | 11945700 | `0x33665ceb…3ed54670` | `0x195d91e0…4bff93a1` | Posted | [tx](https://sepolia.etherscan.io/tx/0x0e6aaf83d89e586eab4f802629eab82933e3c92e81d48930eba6dc9cf76fdb0a) |
| 25 | 5974712 | 11948246 | `0xbd10975d…d064ea61` | `0xb2ddd215…1d559ce3` | SLABreached (→ #3) | [tx](https://sepolia.etherscan.io/tx/0x46fb0cd9fc91220aa4334c4297b4fbcc0584fd2b3a8dbeb30aeafa0ddb049a31) |
| 26 | 5974826 | 11951049 | `0x32430984…ae7b8b3c` | `0xd9420b62…baeb42a4` | Posted | [tx](https://sepolia.etherscan.io/tx/0x73540d61bab4ced599fbe069ef37db81928c4f2a6831b22b0c3f4ec88332cccf) |
| 27 | 5974899 | 11952869 | `0x5a5c5c1b…6af0e69e` | `0x81671fa7…b147e695` | Posted | [tx](https://sepolia.etherscan.io/tx/0xb83b7d165d1782735c0f60c0608adfe530ee00f38a7a2dc6e3cafccd71778cbe) |
| 28 | 5974982 | 11954929 | `0x5a5c5c1b…6af0e69e` | `0x81671fa7…b147e695` | Settled (→ #27) | [tx](https://sepolia.etherscan.io/tx/0xc844595f887dcef964f62ceaa1594ebdc1541cc3dbe16eddecf13807665af77e) |
| 29 | 5975047 | 11956542 | `0x32430984…ae7b8b3c` | `0xd9420b62…baeb42a4` | Settled (→ #26) | [tx](https://sepolia.etherscan.io/tx/0x5455c65c594afa401698db6236ebc41e0e3cf2c043957d833706345b21d8c105) |
| 30 | 5975105 | 11957962 | `0xac0ea661…ab359d55` | `0xb4a54569…21f426aa` | Posted | [tx](https://sepolia.etherscan.io/tx/0xeeee5a700933b11a2fa44af2324338f261dce6551fbf4a9fd89592d43e5b0ee1) |
| 31 | 5975185 | 11959944 | `0xac0ea661…ab359d55` | `0xb4a54569…21f426aa` | Settled (→ #30) | [tx](https://sepolia.etherscan.io/tx/0x5b182d12a1057e3f6cff74590ce9a79a7d7b8ff54b2964cfdcc1bcbfbd5d3370) |
| 32 | 5975274 | 11962133 | `0xa52ab7d0…95776a2d` | `0xc0c948e4…c7a5e7b3` | Posted | [tx](https://sepolia.etherscan.io/tx/0xe05557609561801b132ab6b8bccce473ac7ee14768fe588eae56cf9795cb5fd4) |
| 33 | 5975339 | 11963749 | `0xdd73d3fb…8f65730c` | `0xfc9f1fb1…c4cead54` | SLABreached (→ #4) | [tx](https://sepolia.etherscan.io/tx/0x492d6545888f44c69ae463414db4a3784c70db9cc2854b22fa9d1be8988baa44) |
| 34 | 5975393 | 11965087 | `0xddbeab70…014dcf0b` | `0x73bb3078…6ebf17c2` | Posted | [tx](https://sepolia.etherscan.io/tx/0x50ce1a506504912652d7ace6e117f928ac05058eba0f5e6555dba71e9a147864) |
| 35 | 5975473 | 11967071 | `0x5dc2fbba…0eade9ed` | `0x3fa21fc5…51591615` | Posted | [tx](https://sepolia.etherscan.io/tx/0x5511eddc9eac869848919c34e9a43a33cd525e8f850e4fc57402cd5ec59e5e0c) |
| 36 | 5975562 | 11969259 | `0x60fc831c…2b1e4124` | `0x5d5d5695…41fc25e2` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0xc57a91a6d2d6a196a372df6342f448034c90d9d8c589a9d69b89c1dcdd02c3a4) |
| 37 | 5975627 | 11970875 | `0xd7281c70…1ef3d2ba` | `0x12712230…61fd8dc7` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x6f7e89a090a7b9b072d431c87db8acd4fc7188c2427e02d90ea356e2912e170e) |
| 38 | 5975680 | 11972194 | `0x49ecb7e0…03231b43` | `0xdc6f079d…486fbe96` | SLABreached (→ #5) | [tx](https://sepolia.etherscan.io/tx/0xcddfe3e17fd8e781ac93a763d35a7e686903e67c8bf0031ba15a7683976c58bd) |
| 39 | 5975762 | 11974209 | `0xf33a6016…80a169f1` | `0x17431085…a65ed5c4` | Posted | [tx](https://sepolia.etherscan.io/tx/0xe0e9b408134eabf10ed5e51b8d973b234f25a8c1c042e14284d5f7fd1cb8bcdf) |
| 40 | 5975848 | 11976330 | `0x55d1ff1e…fda166da` | `0x4feb1afa…dc6d3ce1` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x19ca021ff661e8d54cc97cedbb25cdbaa025d33779e7312e2f08ff2c393edc02) |
| 41 | 5975913 | 11977968 | `0x656d123a…fd59c41e` | `0x7ff20122…bacfcc23` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x962375b4ce3eec7c00932f539c72159d1d7eef2d7a681de4ed0b7575926daffd) |
| 42 | 5975966 | 11979292 | `0xf33a6016…80a169f1` | `0x17431085…a65ed5c4` | Settled (→ #39) | [tx](https://sepolia.etherscan.io/tx/0x3931f4457c500eb2f4e87aa2ea7c737a313410676f6d341ddbbc142711f16d9c) |
| 43 | 5976048 | 11981320 | `0x11b32a7c…5ded591d` | `0x0453fa59…7d8468b0` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0xb1aa91d9540c06dfe5c71fc06b6242cb96db9e757adc78a8c68b0483f51ddec9) |
| 44 | 5976128 | 11983265 | `0xc1cbf6a7…3a380cdc` | `0x19f7db7c…78eb3613` | Posted | [tx](https://sepolia.etherscan.io/tx/0xfc9db35b1978ac681f966f8dad075b29508a52ecb1b0a8b09fce0d4d3b9c62be) |
| 45 | 5976188 | 11984741 | `0xc1cbf6a7…3a380cdc` | `0x19f7db7c…78eb3613` | Settled (→ #44) | [tx](https://sepolia.etherscan.io/tx/0x0d5475b139da898dbca3196bd0df44ea44ec083202db72af869f855e66beb874) |
| 46 | 5976246 | 11986160 | `0x6bf7169f…a4b90681` | `0xec23e91e…256187fa` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x4349c9d1d923aa397fbe137370ac9f60030dce85667c1565e42b20ec71aef76c) |
| 47 | 5976337 | 11988400 | `0xf057dd55…4da28574` | `0xfb41a648…7449006f` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x765c4ebc3c9b82c4d20016d50aee6b93f83903cdb98b15aff89af35a4eade1ef) |
| 48 | 5976420 | 11990453 | `0xc4f7606f…470db63f` | `0x6b5cf1da…2dbf41bb` | SLABreached (→ #10) | [tx](https://sepolia.etherscan.io/tx/0xb44cc3dad0dc1a56c3b031e04badf851fe53fe17c1545549494778697216f846) |
| 49 | 5976478 | 11991874 | `0x64343cb6…22a48d9c` | `0x4a911c1e…6d6ac078` | Posted | [tx](https://sepolia.etherscan.io/tx/0x67e156b826ecb8dca81e1a97c5d941f53a8396ae9d1c972664293fa874157b2d) |
| 50 | 5976535 | 11993288 | `0xade37a72…5769c0b0` | `0x8dd81bbb…6ee9b34b` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x9b6779288f9791d43fea987cfde26b3829ae251b6501de2eed5645eb079bfaa9) |
| 51 | 5976626 | 11995509 | `0xce15264b…58d482bd` | `0x19ad67c6…b61cab81` | Posted | [tx](https://sepolia.etherscan.io/tx/0x86e19d2f8fb6d1754afe91088cee9be629838c0764f664247fea1d1a82b4fd4f) |
| 52 | 5976727 | 11998030 | `0xd38b1bc6…ca388eba` | `0x002445ab…74d80f4b` | SLABreached (→ #11) | [tx](https://sepolia.etherscan.io/tx/0x50cf7659513eeaacf13a46ee5faf56da0bb671519669b34c40e6cd220362522e) |
| 53 | 5976846 | 12000987 | `0xd636ad79…f83c2e66` | `0xdc536b66…844b96fb` | Posted | [tx](https://sepolia.etherscan.io/tx/0xcf4e5b5047038961d01a949b6b5800453add2c0c655a823ceec901cbcd709e26) |
| 54 | 5976917 | 12002740 | `0xee54b0b0…9f8ed7b4` | `0xac36ec43…93430c21` | Posted | [tx](https://sepolia.etherscan.io/tx/0x93bec44ccbe86b9d760f3cc9920e3c9b2e1ba04f82d7e38694c5c649c9470fec) |
| 55 | 5977006 | 12004955 | `0xe028e6ff…ad87fdee` | `0x7032ccd3…8f1d72c6` | Posted | [tx](https://sepolia.etherscan.io/tx/0x4fec2edcdd3c5dcfd6540565698b2907d225862ba76a0a126e95f5092261652c) |
| 56 | 5977077 | 12006724 | `0xe028e6ff…ad87fdee` | `0x7032ccd3…8f1d72c6` | Settled (→ #55) | [tx](https://sepolia.etherscan.io/tx/0x835aaf3c9330f0b0e6dd61a7c1e74743ec9aabe19dcccc4539ead8d5a261f6b0) |
| 57 | 5977128 | 12007982 | `0x2342f2e5…8976d4f4` | `0x43dec7e2…c8b63d93` | Posted | [tx](https://sepolia.etherscan.io/tx/0x89d97b1b5a7478a2486c9a823f8baedae4f09d5c30f9123f2d93d38c22a2bb09) |
| 58 | 5977212 | 12010084 | `0x2342f2e5…8976d4f4` | `0x43dec7e2…c8b63d93` | Settled (→ #57) | [tx](https://sepolia.etherscan.io/tx/0x49d9b047109d100103cc20e70c254bffcbe85f04d15eb887f1bbf572a490416d) |
| 59 | 5977301 | 12012323 | `0x96aee066…6c465632` | `0x1185b6c0…ad9d9aad` | Posted | [tx](https://sepolia.etherscan.io/tx/0x7d840226c132d35f1ca23b3468f2228b5712f02a2dcfcfed38fe4b7a73bf7595) |
| 60 | 5977420 | 12015293 | `0xe78c26de…c616c680` | `0x4dabf810…b0866d49` | Posted | [tx](https://sepolia.etherscan.io/tx/0xc23ee37c7aa1fae2dc7e53327667b809cf59637806ee3c152ed22aa7a0b67591) |
| 61 | 5977502 | 12017338 | `0x2d33f12b…1f47caa7` | `0x42fb78bf…b0f038a6` | Posted | [tx](https://sepolia.etherscan.io/tx/0x6dd697c1b286dc76231e04572d715111b597ad27ba7b344db20a3cbdd4084f76) |
| 62 | 5977592 | 12019569 | `0x7aeb6d58…d2c3b034` | `0xde6173f6…223d2443` | Posted | [tx](https://sepolia.etherscan.io/tx/0x38305aa9f08ca59e8cc760df0801f9995a7c023f11090f7376988813bcc23500) |
| 63 | 5977711 | 12022554 | `0x02bea932…8336f9b0` | `0x5cb10389…1c7c09eb` | Posted | [tx](https://sepolia.etherscan.io/tx/0xb4bfe44db7e6b967ef5b19c64be76eee0d2035d616309dd1e691999e09aef99c) |
| 64 | 5977790 | 12024516 | `0x1dae25a6…ec0d3368` | `0x3e6a640d…f9477406` | Posted | [tx](https://sepolia.etherscan.io/tx/0x7dc598098dc92dbddf27c258744e26b301247fb99011832e74d5a780bd377ece) |
| 65 | 5977878 | 12026693 | `0x583d3996…83fcf14b` | `0xf990178d…4fd34d4d` | Posted | [tx](https://sepolia.etherscan.io/tx/0xb85254fc6c63f108f12b13cdd4e4959edd6da500da8a8641ead05d1598bcfecb) |
| 66 | 5977993 | 12029554 | `0xf2f2076b…b857f344` | `0xbf82fb5b…75e3bf23` | Posted | [tx](https://sepolia.etherscan.io/tx/0x0b6ff2f4fd7e80e0925878e37c5a52ccd07a6ad46bfca535441905068dec677a) |
| 67 | 5978075 | 12031594 | `0x905d3fc6…eb037aa2` | `0x81f96f34…2e4de2f2` | Posted | [tx](https://sepolia.etherscan.io/tx/0xd6c3c30734dee1865a023c3db805c93b83fabb125c2f1acffc051532fb6401f3) |
| 68 | 5978159 | 12033691 | `0x66c51401…61d35d78` | `0x1c025291…b54d871a` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x24dc45a20cd45f8da96454978730f1218bd08358c0aaa606e7787f4b8b0c604c) |
| 69 | 5978221 | 12035219 | `0x905d3fc6…eb037aa2` | `0x81f96f34…2e4de2f2` | Settled (→ #67) | [tx](https://sepolia.etherscan.io/tx/0x20e17bd4437908e8dceb6e82c784019dde8f59dbff294271b5d092a31397c239) |
| 70 | 5978271 | 12036460 | `0x8e904776…19a9ee63` | `0x38198578…d9d6c262` | Posted | [tx](https://sepolia.etherscan.io/tx/0x83b0d3ab979ead8f66948a7aaa6cac56041cb06695f232d807dc1a2beda9376c) |
| 71 | 5978369 | 12038899 | `0x8e904776…19a9ee63` | `0x38198578…d9d6c262` | Settled (→ #70) | [tx](https://sepolia.etherscan.io/tx/0xd411b720c9518db8ba5fde5cd5f8934a7ca132fc7e21db6660e32ca8b120f7ef) |
| 72 | 5978459 | 12041158 | `0x43839fa1…e3e9148d` | `0x0da1c820…e9fd1522` | Posted | [tx](https://sepolia.etherscan.io/tx/0xaf4b5a7be13c7f96df7767db4357f8d3622c4824ca393dc9923db79e92b9ea99) |
| 73 | 5978566 | 12043823 | `0xfd74e99a…b69ef640` | `0x6c3e398e…428fff58` | Posted | [tx](https://sepolia.etherscan.io/tx/0x94eb9a4f9b3083fc7563d9dd277568df80b50d2050bd06f79cb823358b764b0f) |
| 74 | 5978657 | 12046074 | `0x3349d585…9df33d5f` | `0xedcf7e37…10df1a9a` | Posted | [tx](https://sepolia.etherscan.io/tx/0x1d94c0401ee9554b34c3c30a4e373d856b6934a3a37e1bd30c9035f7d8525989) |
| 75 | 5978775 | 12048996 | `0x3349d585…9df33d5f` | `0xedcf7e37…10df1a9a` | Settled (→ #74) | [tx](https://sepolia.etherscan.io/tx/0x5365f3f153319d5bd4250b1797fa88f5a4354c14d74b4461cb3c05f7594b51a1) |
| 76 | 5978889 | 12051825 | `0xea322345…1604f722` | `0x47f92b69…17f39a6c` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0xbb8eb3954102b3bb61f38484cf8ed59a6059ab08bbcf8828083217826b5acca5) |
| 77 | 5979047 | 12055718 | `0x51f62c0b…bed61499` | `0x387b394e…1dc3a3a9` | Posted | [tx](https://sepolia.etherscan.io/tx/0x3ac1a896e7a65aab0e92dc037e3c332fa50414670ed514bb5403276c09a94932) |
| 78 | 5979156 | 12058439 | `0x5042f233…62da4447` | `0xe8e29c70…24f99ebb` | Posted | [tx](https://sepolia.etherscan.io/tx/0x5f154fe24b2760573d8a50de8f55c42055bf198b364cd9c6d80e729b0baa0ca1) |
| 79 | 5979236 | 12060410 | `0x5042f233…62da4447` | `0xe8e29c70…24f99ebb` | Settled (→ #78) | [tx](https://sepolia.etherscan.io/tx/0x7cfe58411e880f1bf385d523478af213271a4c2a940c13cdfb323ecb0afbd64d) |
| 80 | 5979337 | 12062909 | `0x6e3ea994…cd98f537` | `0x18725723…79685810` | SLABreached (→ #18) | [tx](https://sepolia.etherscan.io/tx/0x51f646e304b4d9e3f74dc788794be7d487b4aede51350017835c6507d0c182ac) |
| 81 | 5979449 | 12065686 | `0xfccbec6d…c132f7be` | `0x701a5ace…17ff3480` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x3c82ea63b6ba89692b3989e0114aae72b8374c8be1c444bf7090f9b00641a3e2) |
| 82 | 5979528 | 12067558 | `0x42209815…4ea6ba1e` | `0xddc7d9c7…18641011` | Posted | [tx](https://sepolia.etherscan.io/tx/0x32acdd3bf083ee0558c96deee3a3f3b28d34e1014682452d448e16d549789c96) |
| 83 | 5979629 | 12070063 | `0x42209815…4ea6ba1e` | `0xddc7d9c7…18641011` | Settled (→ #82) | [tx](https://sepolia.etherscan.io/tx/0x8c12f9600922fe1a14236fa2d96b6ac7c624963bd614726e386413462de371c8) |
| 84 | 5979737 | 12072734 | `0x45c8d7cd…65649dd3` | `0x94e2a531…f8d0f964` | Posted | [tx](https://sepolia.etherscan.io/tx/0x33ea63a62917d6b5cd28c019b14525ba3bd937ae680c9a2faea89c1a12bc9628) |
| 85 | 5979815 | 12074645 | `0x3311e824…d3046c95` | `0x5ebf7e7a…0b3bbb1a` | Posted | [tx](https://sepolia.etherscan.io/tx/0x1e834a7b1633668f2ec1ba46a02a8884a12d4c6591fe843fea87ae21a73c15f8) |
| 86 | 5979912 | 12077016 | `0x3311e824…d3046c95` | `0x5ebf7e7a…0b3bbb1a` | Settled (→ #85) | [tx](https://sepolia.etherscan.io/tx/0x083abceba806480c16eb92a72b6c333e30c4c004b0a2cfb7aac53c6deb1ed5cd) |
| 87 | 5980019 | 12079648 | `0x45c8d7cd…65649dd3` | `0x94e2a531…f8d0f964` | Settled (→ #84) | [tx](https://sepolia.etherscan.io/tx/0x39c4eb2ff58dfe94b98836b5bb3f100306309f1339e21a27bf408528175846d7) |
| 88 | 5980097 | 12081595 | `0xb6a04d37…21e9bbce` | `0x9e422d36…cba137c6` | Posted | [tx](https://sepolia.etherscan.io/tx/0xd859abd6e4cdf77f233ba15d8df7c141daaab2466a2372db47cd363b41ecc789) |
| 89 | 5980185 | 12083751 | `0x73d196ca…76e328a4` | `0x6b16df04…12cdbdf8` | Posted | [tx](https://sepolia.etherscan.io/tx/0xe607fd3445d37bcf692663f9847785f572bb7b15cf42c56b2612301f17adb5a4) |
| 90 | 5980291 | 12086386 | `0xc1ba6e2b…deafc2bc` | `0x0645f3ce…b38337c9` | SLABreached (→ #19) | [tx](https://sepolia.etherscan.io/tx/0x6ee3e1d7eface1d0338df62e8d741a82f6d1e80dfe935e9c5a40e43cda98b145) |
| 91 | 5980385 | 12088631 | `0x1aae27f0…18896bba` | `0x2805a016…425794cf` | Posted | [tx](https://sepolia.etherscan.io/tx/0x7d4452712bed91c2df5de375db9558d762f12dd5d8133ca452659990e6e41511) |
| 92 | 5980476 | 12090758 | `0x9112f67f…cd2d8390` | `0xa45d144d…1d6c05ca` | Posted | [tx](https://sepolia.etherscan.io/tx/0x30c8225359d8307aeec9093b84a3eb2ce523429dddad58a22698534244eb77ac) |
| 93 | 5980582 | 12093243 | `0xa5d29e26…5d49a243` | `0xa85ea844…99444171` | Posted | [tx](https://sepolia.etherscan.io/tx/0x39004cdd28f84fa28768c43e9c633810a6c235eb61124858503d2ff3d40dc7c7) |
| 94 | 5980676 | 12095498 | `0x4dd178b2…0df2d523` | `0x490d1f85…4ff16e12` | Posted | [tx](https://sepolia.etherscan.io/tx/0xdf166dc09619dd746304e88c776ac7223a602ec0c89bb68d2ea4ec929df535f0) |
| 95 | 5980797 | 12098508 | `0xeba2d148…f2f8e572` | `0x96a59aaf…d3bd045c` | Posted | [tx](https://sepolia.etherscan.io/tx/0xae471a636b65667574516aa45f4d19a72136d5fc4834e08d30dfc48c817e66cb) |
| 96 | 5980912 | 12101354 | `0x747ef11b…5e199abd` | `0x0bfb68af…3fb2f56a` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x38f7993531e05d035b9791e4306fb11a287cea4ae90c649821b8621d753e70b0) |
| 97 | 5981071 | 12105278 | `0xeba2d148…f2f8e572` | `0x96a59aaf…d3bd045c` | Settled (→ #95) | [tx](https://sepolia.etherscan.io/tx/0xac944103539f015f34ae0411e1faa6918f3f34b5d45b1dcebe7304f981f09415) |
| 98 | 5981172 | 12107777 | `0xd457254a…a7d2a2c9` | `0xce804eb4…4ec89e83` | Posted | [tx](https://sepolia.etherscan.io/tx/0x861f28aa28a8326b72758856837c7e3bb8d06eb36d9ee421cbb67ef237ce898c) |
| 99 | 5981251 | 12109719 | `0x919942f2…aa10e74e` | `0x8ec0c9e0…75f0c353` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x82ddeaaff2cc672aabb23bbce6e2504f908a3fc61424b2eb9e7f889bfb6286ab) |
| 100 | 5981351 | 12112155 | `0x00aa0dc1…8ce3ff2b` | `0xf760a247…82ff3593` | Posted | [tx](https://sepolia.etherscan.io/tx/0xaa31b7f94c00dbf4bb5aa761de41550d53d9c75311a2823591171974ff3babec) |
| 101 | 5981476 | 12115248 | `0x00aa0dc1…8ce3ff2b` | `0xf760a247…82ff3593` | Settled (→ #100) | [tx](https://sepolia.etherscan.io/tx/0x2b7e1542a085266a5058e19299f2f4aceb09b48e7347298803af8720925be8b7) |
| 102 | 5981651 | 12119575 | `0xd230daa9…feed1400` | `0x1fa38c99…afafdcb8` | Posted | [tx](https://sepolia.etherscan.io/tx/0x1286f3b84bfcb124f200bfff8be61d1b34ea746aa55f933bf97c4a52d1c2ab28) |
| 103 | 5981753 | 12122090 | `0x4f9b908b…82b077d5` | `0xaed52045…6f9683d0` | Posted | [tx](https://sepolia.etherscan.io/tx/0x455d7f6808f1ca131de0efa86dcc54ff98eddb711ca979ea3347ab8c2ea53009) |
| 104 | 5981831 | 12124037 | `0xe87fd058…f0f57f70` | `0x1d4f88a3…0e71ea12` | Posted | [tx](https://sepolia.etherscan.io/tx/0x2049c1bad22427a74d228192f89266f8e722cbfaf091b5cf2af28915bab12ab2) |
| 105 | 5981932 | 12126525 | `0xe87fd058…f0f57f70` | `0x1d4f88a3…0e71ea12` | Settled (→ #104) | [tx](https://sepolia.etherscan.io/tx/0x07ac567c1f920584681376f4ff2868ab880334487888c30dc86816b54e7b03dc) |
| 106 | 5982041 | 12129224 | `0x5a5cb5e8…feb993f4` | `0xc8a7db5c…77feb233` | Posted | [tx](https://sepolia.etherscan.io/tx/0x51be00fb34fa4e6803de7a8043001227c565c24ca5db28abc7fa62d6c64b97b8) |
| 107 | 5982117 | 12131124 | `0x5a5cb5e8…feb993f4` | `0xc8a7db5c…77feb233` | Settled (→ #106) | [tx](https://sepolia.etherscan.io/tx/0x2b69370306958f04a42968c5c2a2ec80ad073501c71e8f45e55a4970e4726f7e) |
| 108 | 5982207 | 12133345 | `0x4b339db7…4663a2af` | `0xfc867094…6199a5b8` | Posted | [tx](https://sepolia.etherscan.io/tx/0x3c9b1d334e9a4be5447d9a961d55f0afebd015980120aba274a7014c8a8c7969) |
| 109 | 5982314 | 12135994 | `0x4b339db7…4663a2af` | `0xfc867094…6199a5b8` | Settled (→ #108) | [tx](https://sepolia.etherscan.io/tx/0xd3fd69ab79e6c6904002c825ede2f0020479a82786b5bd26411f2178c682145c) |
| 110 | 5982405 | 12138260 | `0x50af0a78…a943ae85` | `0xfc58ff70…effa13a7` | Posted | [tx](https://sepolia.etherscan.io/tx/0x2fb1adc6f068b67e62dcd60691174c8f3da8e82105fda4c11b5a133f20fa50a1) |
| 111 | 5982500 | 12140603 | `0xd679e0e1…fd16dcff` | `0x0781317d…c1d216e5` | Posted | [tx](https://sepolia.etherscan.io/tx/0x478e135bf70b9eaec89dec68a8c7415d160a1f1dcbbe3384ac2415683d5aa7c2) |
| 112 | 5982608 | 12143245 | `0x449d7c2b…9f7a963e` | `0x3a72186a…61c22c0b` | Posted | [tx](https://sepolia.etherscan.io/tx/0xf0c0fe3c46c13aaf8476695f40193dc6311dbeff6bd92ca33632990cb6a0dd62) |
| 113 | 5982693 | 12145352 | `0x51654fe7…8e1aea15` | `0x8ac6d28b…0d769441` | Posted | [tx](https://sepolia.etherscan.io/tx/0x5b40368a0ea12a86ecb4c343f9560b0a49b09e07c6a2ff76af0d1ec5e46bedde) |
| 114 | 5982808 | 12148186 | `0xf3346086…c7a08c0d` | `0x88f5e1a7…6592c892` | Posted | [tx](https://sepolia.etherscan.io/tx/0x163f14cbb36e4a5f742837dfaf49b88aea8098d086c8eb016e2cce303336de1d) |
| 115 | 5982933 | 12151249 | `0xf3346086…c7a08c0d` | `0x88f5e1a7…6592c892` | Settled (→ #114) | [tx](https://sepolia.etherscan.io/tx/0x304a50e099f56ae077a8f47af75deb9f3473ae3327dc6e56feb11dd419f5fdac) |
| 116 | 5983101 | 12155375 | `0xe48122a5…24eee8a9` | `0xd44e937b…00c5ca77` | Posted | [tx](https://sepolia.etherscan.io/tx/0xa5b20e93d0efacca58aa63bd47cb8725642e4035e60034ff923cd1a93bdb1a05) |
| 117 | 5983209 | 12158035 | `0xe48122a5…24eee8a9` | `0xd44e937b…00c5ca77` | Settled (→ #116) | [tx](https://sepolia.etherscan.io/tx/0xfb54a1dd70b90b34bd09ca8c1a228fc11d8cdc31bb2f84544367034ed7e6a477) |
| 118 | 5983385 | 12162326 | `0xc37abbcd…3f1690fb` | `0xdbb243f2…f121adfe` | Posted | [tx](https://sepolia.etherscan.io/tx/0x037194fde1cbba74e675188c1eb76a065b09f4c2f05664b33741567cc9548c2d) |
| 119 | 5983489 | 12164857 | `0x9c292e52…702f61ba` | `0x2431069f…a9411352` | Posted | [tx](https://sepolia.etherscan.io/tx/0xd9fd209c765d29fadcf064e8eda6f56f26e0647759214b5294cf867663390bd4) |
| 120 | 5983574 | 12166909 | `0xc3a01136…c7c54503` | `0x75a20c11…e37a5034` | Posted | [tx](https://sepolia.etherscan.io/tx/0x88b5f66d8de97c67276a13d2093a837ca3f7e48865d74983b42c779536ae25b1) |
| 121 | 5983731 | 12170691 | `0x71d7b598…7d2dd460` | `0x33e2ece1…2f40ffc9` | Posted | [tx](https://sepolia.etherscan.io/tx/0x1f197f1d6681b80e76b7e9128ada465123f66c599cff4749a831f2efef6242e7) |
| 122 | 5983856 | 12173641 | `0x71d7b598…7d2dd460` | `0x33e2ece1…2f40ffc9` | Settled (→ #121) | [tx](https://sepolia.etherscan.io/tx/0x6740588c7f9b729bdd02c7f1e0098c2c978f7003dc75625f2220867a0775dce1) |
| 123 | 5984014 | 12177254 | `0xdd227ca5…c1d45a15` | `0x157d10b0…f3499088` | Posted | [tx](https://sepolia.etherscan.io/tx/0x1474520e6b2cfa7166c315acd49f490f783f14839e5bc319925281d92d1bd86f) |
| 124 | 5984142 | 12180161 | `0xdd227ca5…c1d45a15` | `0x157d10b0…f3499088` | Settled (→ #123) | [tx](https://sepolia.etherscan.io/tx/0xa085be61eb2f0dd8519d89caeff3c11ef765edfda8716110dcf3d0982ff3dc96) |
| 125 | 5984291 | 12183708 | `0x34466bbf…437196ef` | `0x161ea7f9…d1087be6` | Posted | [tx](https://sepolia.etherscan.io/tx/0x196e5ffe507472afef141cdd150b5034c12dd86d3abbe087b517f22ab219d5fb) |
| 126 | 5984424 | 12186888 | `0x79a1f853…2ac836da` | `0x3589f3a1…11e68f04` | Posted | [tx](https://sepolia.etherscan.io/tx/0x975babb18e13ea9758da0da43abe8b01ae3fe87e3c6082d30d123fb387f9135e) |
| 127 | 5984524 | 12189303 | `0xcc6516f4…aed1fcb1` | `0xb520dae0…cde69b84` | Posted | [tx](https://sepolia.etherscan.io/tx/0x54b4c1f8a3d43215f9443ee3eca0a2f9c58b61d44f7e6022285d8ad4c66bdf47) |
| 128 | 5984633 | 12191911 | `0xd9023940…3dd1e70e` | `0xd9d62f0f…6644b0c3` | Posted | [tx](https://sepolia.etherscan.io/tx/0x5aec119e69da89976e4645be1bd635c3003070be50745961c8b09e1a7378cd2d) |
| 129 | 5984722 | 12194069 | `0x864d0c3a…ed2763d6` | `0x72dc9a7d…40a63b46` | Posted | [tx](https://sepolia.etherscan.io/tx/0x738f2f7d6de42573b8405812278787b2db41454e1f7c7e4212fc550614d7ba92) |
| 130 | 5984923 | 12198909 | `0x864d0c3a…ed2763d6` | `0x72dc9a7d…40a63b46` | Settled (→ #129) | [tx](https://sepolia.etherscan.io/tx/0x25e2ee1bff29dbee9e1c994d6cc77ae7347b9cd41e2e19ec592bc69d67ed666a) |
| 131 | 5985040 | 12201699 | `0x8bc528b0…bf7c7b64` | `0x236c4a71…8d4d5020` | SLABreached (→ #20) | [tx](https://sepolia.etherscan.io/tx/0xb34bdb7c7aef848e60895543e3afbb291a9442d1881480ddf29712c0cf40bbd6) |
| 132 | 5985194 | 12205406 | `0x94206c0f…3fa56821` | `0x0477715d…0863db1d` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0xba906366d5e18d526aaaac03fea9b01c04f30ce11b5975a849efee8d18469ba6) |
| 133 | 5985310 | 12208220 | `0x10e06518…1e77ec59` | `0x17e374ad…d451b86e` | Posted | [tx](https://sepolia.etherscan.io/tx/0x84bb8ef87d09d20b10c853d2f989e50fcdc77d90981d6247ac6980f76dc82cdb) |
| 134 | 5985473 | 12212138 | `0x10e06518…1e77ec59` | `0x17e374ad…d451b86e` | Settled (→ #133) | [tx](https://sepolia.etherscan.io/tx/0x17dad49d6d56dee2b1594cc22fabd2ab52b813f87b14b84f8a84c92654fc815e) |
| 135 | 5985597 | 12215127 | `0x3d1dbd35…201bc403` | `0x80cf88a4…3f7b9219` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x2716f68036c0e4829a156f53c9d473229e91421b6af1facf5f5159de2d75c22d) |
| 136 | 5985758 | 12219027 | `0x82a97791…50962446` | `0x0227290a…a6cd3dde` | Posted | [tx](https://sepolia.etherscan.io/tx/0xccda9907e2e5fabba6c7e23276b40baabd0ad4d2b8dd90b9336d0d5d69df1b14) |
| 137 | 5985884 | 12222006 | `0x7e84eccf…ffeefe2c` | `0xa5aecc32…9b5e5a32` | Posted | [tx](https://sepolia.etherscan.io/tx/0xfc33a785f6303eecd7c6ec59ca2a0b9f6cd97cdf35f30c72268bbc9be65e665d) |
| 138 | 5986043 | 12225692 | `0x7e84eccf…ffeefe2c` | `0xa5aecc32…9b5e5a32` | Settled (→ #137) | [tx](https://sepolia.etherscan.io/tx/0x787b11192812525415953eab325049f90e21366049c079f1bdaa60589c55810d) |
| 139 | 5986166 | 12228565 | `0xa3d9f577…aee14f41` | `0xf1b4b4f1…17ccefaf` | Posted | [tx](https://sepolia.etherscan.io/tx/0x92c564e683040d82f108e00a443166a81f8a1cb122dc7ce8297becf32745c8dc) |
| 140 | 5986317 | 12232084 | `0x3a1afd91…c23f12ed` | `0xf36bbb16…4c39ea89` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x4863604369d3663ca367afe88b5021f9411a78a9674250c091bf23cc1122b968) |
| 141 | 5986449 | 12235180 | `0x0579a6e1…8a03df25` | `0xcc37a691…f5b529ec` | Posted | [tx](https://sepolia.etherscan.io/tx/0xc01e57067c6c6c79c49d387bf0652e26f2e52f007569ef7df1e2c9eda6b3d3fa) |
| 142 | 5986610 | 12238976 | `0x42596333…3d439f5a` | `0x1ab26900…08b4c02e` | Posted | [tx](https://sepolia.etherscan.io/tx/0x08f5f8f760ef97988a5fff2b6cf3539a09dafeb0dc8c08fdaf853ecb5aa39751) |
| 143 | 5986745 | 12242113 | `0x4c181dfb…e3ddb3d0` | `0x05e9d2d9…d945bad9` | Posted | [tx](https://sepolia.etherscan.io/tx/0x334af55a3430eefc05c274a43142a92a97252da57d5f8a217e1a44f2a84573a2) |
| 144 | 5986963 | 12247165 | `0x4c181dfb…e3ddb3d0` | `0x05e9d2d9…d945bad9` | Settled (→ #143) | [tx](https://sepolia.etherscan.io/tx/0x12d163e050802e0fabeb9f3aa0f2be756796370af39ce90926eca26ecbb879ac) |
| 145 | 5987254 | 12253915 | `0x0d895e80…92791fb4` | `0x7de18bf5…e2806db3` | Posted | [tx](https://sepolia.etherscan.io/tx/0xda8b0b4c35a7201c82172327defd22c946eeffb2fcddad213626d56c84a7a2ab) |
| 146 | 5987601 | 12261561 | `0x09d4f272…2161bb0c` | `0xb99a89cf…7ce881b4` | Posted | [tx](https://sepolia.etherscan.io/tx/0x55cbae79847ecc0a0b844c058f71e36e919a9be682d48623ce17281d51427fef) |
| 147 | 5987900 | 12268211 | `0xb4c85463…c3237ee3` | `0x3863eaaf…f6c3ca30` | Posted | [tx](https://sepolia.etherscan.io/tx/0x66783e5d94212158a39a204187f7f1ae1eb999c080612d90c3ce0879c097bbda) |
| 148 | 5988054 | 12271685 | `0xd4b89729…2f50793e` | `0xc7d73c06…e44fb633` | SLABreached (→ #23) | [tx](https://sepolia.etherscan.io/tx/0x63bba34c47ec67cfc8e4aa9e81d65b028481c33204051d7143e6fcb889ba1263) |
| 149 | 5988180 | 12274484 | `0xcd4e248d…cc36cfdc` | `0x69898416…0e786600` | Posted | [tx](https://sepolia.etherscan.io/tx/0x60428904665131331b0c621d502b4d726a3520f3fda540962daab175b14bf2d8) |
| 150 | 5988338 | 12277949 | `0x056d6a18…eebf6108` | `0xbdaadc9e…702f78c7` | Posted | [tx](https://sepolia.etherscan.io/tx/0xd8916372c853e808bea397c42a0fe816656f47221a60e62b5fe63e62c9edc7d3) |
| 151 | 5988466 | 12280775 | `0x056d6a18…eebf6108` | `0xbdaadc9e…702f78c7` | Settled (→ #150) | [tx](https://sepolia.etherscan.io/tx/0x0c2bd224a4a04880baa31ced808a3f28764df333f91fcdf67bf29f17f5916c42) |
| 152 | 5988626 | 12284338 | `0x1f9a4022…be8a5bb7` | `0x20215ac1…4bbdb1a4` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0xae59770cef5823f428de0de01ac00882d960519ab6de3dbad6fd71afe5057a39) |
| 153 | 5988760 | 12287330 | `0xc390f36b…eb882f37` | `0xbea25440…e1317058` | Posted | [tx](https://sepolia.etherscan.io/tx/0x545013f3fb2cf9193bdd0f233dba7f23c56e910cc22a45b7bdea537d6e42678b) |
| 154 | 5988980 | 12292379 | `0xc390f36b…eb882f37` | `0xbea25440…e1317058` | Settled (→ #153) | [tx](https://sepolia.etherscan.io/tx/0xa205dec31d4ed19caa1353efcc99a631b3bcd4c9a00426c25a7473b43e7e94f1) |
| 155 | 5989175 | 12296958 | `0x8f07e960…a1606c4b` | `0x1b5f12a9…ff2bb237` | Posted | [tx](https://sepolia.etherscan.io/tx/0xe7404551ca6d0d17628faeb9efb18e400387c248ead8635e01124bd0ed301d27) |
| 156 | 5989290 | 12299660 | `0x9171c447…6f6f7bf3` | `0x91c5a37b…19dd6002` | Posted | [tx](https://sepolia.etherscan.io/tx/0x8248d5b97db0285ada0ae33eacd72a517cac2d47ca0d2a33c7ae93aaf6489287) |
| 157 | 5989492 | 12304414 | `0x9171c447…6f6f7bf3` | `0x91c5a37b…19dd6002` | Settled (→ #156) | [tx](https://sepolia.etherscan.io/tx/0x8f8b835e866c964e858963ba2e8ecd66c2d51a5425d8ac1adecb3e023fb51cde) |
| 158 | 5989932 | 12314704 | `0x950d3e1e…041a7081` | `0x08f6c518…8a278857` | Posted | [tx](https://sepolia.etherscan.io/tx/0xb417b77b570db493ef6415284c7a49cba7cf483e15a81d2e3e0cd36c55205124) |
| 159 | 5990179 | 12320393 | `0xb80d8548…ff5d521e` | `0x90e1dab6…7283b241` | Posted | [tx](https://sepolia.etherscan.io/tx/0xbd24b023f007158ffcfdd6fddc7f46fd323c91b153cc477e40632c226637f7d4) |
| 160 | 5990374 | 12324927 | `0x6c089cb4…a5ce3767` | `0x574df732…995c8a4f` | Posted | [tx](https://sepolia.etherscan.io/tx/0x7adacc0f112b6f2ffaec10b902468c6ffb4e8edc3c762a9efaf41e9d20ca3e99) |
| 161 | 5990553 | 12329137 | `0xeb8c7e5f…0711acfa` | `0xfb1a76f3…73427458` | Posted | [tx](https://sepolia.etherscan.io/tx/0x2e438c389d817631b97c3bbdb0375844fec0e113e948074814e18397f0642c79) |
| 162 | 5990778 | 12334490 | `0xeb8c7e5f…0711acfa` | `0xfb1a76f3…73427458` | Settled (→ #161) | [tx](https://sepolia.etherscan.io/tx/0x1a98d61bb6fd2444165f3df906c3bc9c1758a842a8afad621d9b0a3e528ee4a6) |
| 163 | 5991094 | 12342067 | `0x4b53a277…7cc01c79` | `0xd8205f68…f6cc7f85` | Posted | [tx](https://sepolia.etherscan.io/tx/0xd3845a6fec2e57380016efeff51e18e77b8c30149f7dadf2375d8aa5a4384b4d) |
| 164 | 5991333 | 12347673 | `0xfd787890…098a2b4b` | `0x0be4cde8…ad877c0f` | Posted | [tx](https://sepolia.etherscan.io/tx/0x732491e16a423eaf011a37f62fe88a7e99987de45b8b11b4ec53065bcf973ce6) |
| 165 | 5991467 | 12350716 | `0x8bbd8072…b84a5374` | `0x15a15dc9…81cdaf97` | Posted | [tx](https://sepolia.etherscan.io/tx/0x36c111bc3605ececc9b930eaff2b7b93e39b1c524ff14be4879b42745bc6d872) |
| 166 | 5991550 | 12352610 | `0x8bbd8072…b84a5374` | `0x15a15dc9…81cdaf97` | Settled (→ #165) | [tx](https://sepolia.etherscan.io/tx/0xcc44b3b02ee6f8219b6bd569fd7892fc580c7cafab1af976aa53ca955e405d90) |
| 167 | 5991616 | 12354116 | `0x135603a2…6fa0f821` | `0x916564e1…8899294d` | Posted | [tx](https://sepolia.etherscan.io/tx/0x46a9aefd869903eb9f04ff75b8b805f354116c832a7ba37fed7bf601515418c6) |
| 168 | 5991704 | 12356127 | `0x0051b450…6b6dcb84` | `0x1f6d3399…a2cf25cb` | Posted | [tx](https://sepolia.etherscan.io/tx/0x507892daa76f57dab9542472b497d25da9428af6d485da8e1ee8204544daddc9) |
| 169 | 5991815 | 12358714 | `0x9f4e3def…9f47759c` | `0xfe0a3182…2ce350a8` | Posted | [tx](https://sepolia.etherscan.io/tx/0x56e0862f60d59e834443a901d4362b9aef7610d5223133b717cd42f7194372f1) |
| 170 | 5991897 | 12360638 | `0x4df78d67…d6b6d24a` | `0x419df528…d1ff055d` | Posted | [tx](https://sepolia.etherscan.io/tx/0xecbb3d37702d7da832886d745afee28fa346574fff90ae0d6b365877df9b83ed) |
| 171 | 5991988 | 12362745 | `0x7ac88030…7d5065f8` | `0xf97bfe90…a549318d` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0xf6eb8f628bdf43f2b2befef46db99be4c511643ae2447060a4771b8467a0a1b7) |
| 172 | 5992101 | 12365396 | `0xdc344a63…5187a24b` | `0xa4553536…39be8fdf` | Posted | [tx](https://sepolia.etherscan.io/tx/0x7545c9015cb7c60d485ba355be67b6aa2784b6a2101a92f11d8e8226049775d7) |
| 173 | 5992183 | 12367333 | `0x79928c3d…75e6079c` | `0x34b3b4ee…dba9e90d` | Posted | [tx](https://sepolia.etherscan.io/tx/0x20937c477838a29b7f2640210a09b1c76573feb8330b26fffe6a83f83a50ef8c) |
| 174 | 5992269 | 12369309 | `0x6dfcaea1…d39126cf` | `0xd5fbd421…8c23cfce` | Posted | [tx](https://sepolia.etherscan.io/tx/0x66b4f1bd29eee0eccff1cf9892813b344925ffdf40d3116b3a88ac59db0101a5) |
| 175 | 5992329 | 12370722 | `0x98e00c4e…7a348c86` | `0x167ce030…c0bb6fda` | Posted | [tx](https://sepolia.etherscan.io/tx/0xea68bba955013f8e90e4291ed79be8e60fb642306a01ffe5f2cf8bea0ae680cd) |
| 176 | 5992380 | 12371919 | `0x7f959fce…c00d718c` | `0xe009a3db…734a619c` | Posted | [tx](https://sepolia.etherscan.io/tx/0xdaddaf2a04eae5d0dce2dcdb26270a095340945025fe42fd0317e17c5dae7bd1) |
| 177 | 5992469 | 12373991 | `0x7f959fce…c00d718c` | `0xe009a3db…734a619c` | Settled (→ #176) | [tx](https://sepolia.etherscan.io/tx/0x08e92040ef6c6c3752746eb0c96a0fb6720b18a43098f04e6941d8845fc909e5) |
| 178 | 5992558 | 12376043 | `0x64494294…fa79d263` | `0x60eecab2…2fb7e3a2` | Posted | [tx](https://sepolia.etherscan.io/tx/0x2b948c26380f3a3558d0b2a7f3a8994aa746005c92ce86cfa6d22e9a32876eee) |
| 179 | 5992620 | 12377511 | `0xcaeaea51…802a1de2` | `0xe7494972…2a44ecfa` | Posted | [tx](https://sepolia.etherscan.io/tx/0x8f8f67e7d3761b187a644bdf79a3f817571a9fcdfa1d6114fe322919b1209e73) |
| 180 | 5992672 | 12378698 | `0x0522011b…43fd4436` | `0x78dce863…ee3c29ad` | Posted | [tx](https://sepolia.etherscan.io/tx/0x31b2499005881277761f8b770ab2d02bf3d2e98868cfe93adfdbea78d1a9d45a) |
| 181 | 5992762 | 12380834 | `0x7a0e4940…578e074a` | `0x6e519f03…47cfd592` | Posted | [tx](https://sepolia.etherscan.io/tx/0xa25dbc8c5277d4c4c23414d1675f44949ae7885c114ca143ebc2cf8777497166) |
| 182 | 5992880 | 12383572 | `0xd09bf8a3…6ae1eba1` | `0xaba08b7d…8c69347f` | Posted | [tx](https://sepolia.etherscan.io/tx/0x3bb3ed7df405a0d2018726f1a387b5d517e44d562d045f532d2f41df539d5b6f) |
| 183 | 5992995 | 12386253 | `0x6690f842…f42dfd41` | `0x1d490732…8a380a40` | Posted | [tx](https://sepolia.etherscan.io/tx/0xde884299cdab8527272c2657d3e4ac2ac70ff93b8c6894ea6403ee4f957af017) |
| 184 | 5993157 | 12390036 | `0xc30c77c2…cd3ddff5` | `0xd39ceef3…bc306b68` | Posted | [tx](https://sepolia.etherscan.io/tx/0x6a28d8fa57095d9c01a9cf385d38599e6c4c80dc2c77f01599126a8784f08420) |
| 185 | 5993266 | 12392540 | `0x15f43020…44bc500c` | `0xc99344c0…13cc2069` | Posted | [tx](https://sepolia.etherscan.io/tx/0xfbbec720e07b9fb5c311f4be0654927ec7589aa665dbd24671e71dede15646a6) |
| 186 | 5993346 | 12394353 | `0x9e3f7bb8…71f87854` | `0xcf9c4bf7…ff54d69a` | Posted | [tx](https://sepolia.etherscan.io/tx/0x22083fd1c36d1a298121167661c59bc144f5e88dcd00a9e2fb0ed056eae8bb6a) |
| 187 | 5993441 | 12396506 | `0xe41fd96c…e7b9004f` | `0x4a0061df…ad55e4d7` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x7156cea4397baaa14cbed9d443d6efbc0d1517de581fae023563f0a68d0b2e88) |
| 188 | 5993552 | 12399093 | `0xe4a0fa16…94905773` | `0x207c7d8b…1b0d0489` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x64c23a1f4edce9373d60db47ab52643788a4b8087fece66014b8b74beef98284) |
| 189 | 5993635 | 12401043 | `0x2371dac8…d73a9fd4` | `0xd3497c72…aefc934d` | Posted | [tx](https://sepolia.etherscan.io/tx/0x905040057174f9fd7517bc8121abc712a03f69529706ec491a85d9c40e0a7cb0) |
| 190 | 5993730 | 12403251 | `0xb726e61c…6677d06d` | `0x3245297c…e3d57fb4` | Posted | [tx](https://sepolia.etherscan.io/tx/0xef25b277f99dd7fa2cde65e3ea85a903a3891d9acda3a2cb4e34f8ae1a0b2910) |
| 191 | 5993839 | 12405798 | `0xb726e61c…6677d06d` | `0x3245297c…e3d57fb4` | Settled (→ #190) | [tx](https://sepolia.etherscan.io/tx/0xf36846bb38e836f594869609e96d091bd35521f5a081165c7f490f428bcc23cc) |
| 192 | 5993921 | 12407687 | `0x33665ceb…3ed54670` | `0x195d91e0…4bff93a1` | SLABreached (→ #24) | [tx](https://sepolia.etherscan.io/tx/0xd62375bfcadc6928e089ef3c7768930d8d2a359621d5e6e0c12c63935d59ddb7) |
| 193 | 5994017 | 12409945 | `0xbeeec525…fc994975` | `0x7c3450a8…5fb157d5` | Posted | [tx](https://sepolia.etherscan.io/tx/0xe9fb1055efa09983a2d46e132d6ba6dce9df5d4264a5754be20312e8ce2489bc) |
| 194 | 5994127 | 12412510 | `0x3c88a151…6b6ee634` | `0x0239e3ab…f9b08007` | Posted | [tx](https://sepolia.etherscan.io/tx/0x18f6c2d34b6abbe18eb4b0c342c98191a2c052fa4d597ab22ec29c37886c80d5) |
| 195 | 5994208 | 12414395 | `0x3c88a151…6b6ee634` | `0x0239e3ab…f9b08007` | Settled (→ #194) | [tx](https://sepolia.etherscan.io/tx/0x672a186da259bd50e4ea616070f73f46d3e1423bb9f4883c08fae8be55e72251) |
| 196 | 5994296 | 12416460 | `0xe89782b9…18eb4b1a` | `0xf5d66f35…76fce1a8` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x28e42dfb24a0bcc68ce551ca650f5c8da8c0a432b09afb03a14df0333d4cc588) |
| 197 | 5994403 | 12418979 | `0xf5fd21f8…f2f03e11` | `0x9a688758…b8ad333a` | Posted | [tx](https://sepolia.etherscan.io/tx/0x3871bcb28231f8031f75cb0d8eaaa0abbfc26ee6574b6d05dcb7e3486765dd91) |
| 198 | 5994493 | 12421116 | `0xf0b2adc1…cf9349ec` | `0xf70f181e…cb1e4fb8` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x33e0220691dddf0fc4893bb1fe5d0f12467a7dcbae9d14fad0b59195f98c8116) |
| 199 | 5994587 | 12423289 | `0x834a46d2…e2cef0ee` | `0x8bcbfe0a…962643b1` | Posted | [tx](https://sepolia.etherscan.io/tx/0xba43d8014448b0326d61463ffee9aa99403376b81b02242ed56f5311265f4275) |
| 200 | 5994696 | 12425848 | `0x834a46d2…e2cef0ee` | `0x8bcbfe0a…962643b1` | Settled (→ #199) | [tx](https://sepolia.etherscan.io/tx/0x5ebed19dacb1fcfcbcbf12021b4479d2a4a631375d8bd403bb31588101e5f08c) |
| 201 | 5994788 | 12427998 | `0x9ba892d8…c2219bbb` | `0x904e2771…6ca3f20a` | Posted | [tx](https://sepolia.etherscan.io/tx/0xad34099e981309608f8b2b8c27b2f87d0caf7d74143cbc68e4a16363fe3bd702) |
| 202 | 5994912 | 12430889 | `0x9ba892d8…c2219bbb` | `0x904e2771…6ca3f20a` | Settled (→ #201) | [tx](https://sepolia.etherscan.io/tx/0x448d0ddd99fb6c6c4d3726808e3676e9b696c9d29ce2fead949434d49cc5041b) |
| 203 | 5995027 | 12433579 | `0xa52ab7d0…95776a2d` | `0xc0c948e4…c7a5e7b3` | SLABreached (→ #32) | [tx](https://sepolia.etherscan.io/tx/0xef78d266857c29ae00aad84e4ca4ba90fbfae9f1852f5e7cfc8640e61c9058b6) |
| 204 | 5995185 | 12437221 | `0xfb24da36…272ab5d2` | `0x9b5ff2ce…c58ca48a` | Posted | [tx](https://sepolia.etherscan.io/tx/0x60f2a65f22270e36d055649ea1def5e1b881a6819fbdab47ecba6f25316969e3) |
| 205 | 5995287 | 12439471 | `0x606012a8…2e239fe0` | `0x351c87d6…33fa443d` | Posted | [tx](https://sepolia.etherscan.io/tx/0xe11271506054cb74d0e7d2077715960c479d0833d8af2b211d8e70b761431ba4) |
| 206 | 5995365 | 12441181 | `0x606012a8…2e239fe0` | `0x351c87d6…33fa443d` | Settled (→ #205) | [tx](https://sepolia.etherscan.io/tx/0x1f0c23b35188a3c66f6fcd069eb313f96461d34e5119fad5e956dec7e8595d95) |
| 207 | 5995463 | 12443265 | `0x4ef4c828…dd2cc2ad` | `0x333c26dd…264e3a50` | Posted | [tx](https://sepolia.etherscan.io/tx/0xbfa3f35004ce6dea4e97e3bfc1e186852b9e62c3e35f8c6ce47ee75d919ee4d6) |
| 208 | 5995581 | 12445768 | `0x3d390086…f7b63e2c` | `0x16f284a7…0bd50f4f` | Posted | [tx](https://sepolia.etherscan.io/tx/0x7ec844323b56bd08da2357ef806b47b6789891a4b5d8a13956aa18e99e3106ea) |
| 209 | 5995653 | 12447275 | `0x9ed78156…2d2c9d0e` | `0x3563621e…d1891ec4` | Posted | [tx](https://sepolia.etherscan.io/tx/0xe343e90be90860d8eefee1d5040dfab386686398fdd0972ab2ae8e4577bc2768) |
| 210 | 5995754 | 12449519 | `0x03861ae9…19b2746a` | `0x081e7a71…010c805f` | DuplicateRouted (↻ #1) | [tx](https://sepolia.etherscan.io/tx/0x6bb213e9325fb7df5a75956019167709cc8fd1c7b82b161e5a6087f9fa52eb03) |
| 211 | 5995863 | 12451938 | `0xd12003d1…57c102d8` | `0xb47043a6…bd8b83a5` | Posted | [tx](https://sepolia.etherscan.io/tx/0xc158b339f3dcb1a116e50f93f24a1b33ed280b5e1f9d8da7bf5dfb8403c39b39) |
| 212 | 5995945 | 12453735 | `0x874c5f2b…42410d25` | `0x7a1b2973…ecaaa0a1` | Posted | [tx](https://sepolia.etherscan.io/tx/0x2b90cec4704fd199e87a23921bea4e75bec8a0630852f1e87f0d64c37a62455f) |
| 213 | 5996107 | 12457329 | `0x874c5f2b…42410d25` | `0x7a1b2973…ecaaa0a1` | Settled (→ #212) | [tx](https://sepolia.etherscan.io/tx/0x2b833bbf0299a6b7e816555741e6ed2eaaf196ff07bc615aa5b98342297e6348) |
| 214 | 5996227 | 12459972 | `0xdb9a987f…c742ada8` | `0xa583fd66…9f7333ae` | Posted | [tx](https://sepolia.etherscan.io/tx/0x6dfc33b4922f312e6b3b358dfabfe61bcf728b9c3bbdc2c1a17fb0d1bb02d8df) |
| 215 | 5996320 | 12462028 | `0x8c651376…c1fc77d2` | `0xa982c426…0445c737` | Posted | [tx](https://sepolia.etherscan.io/tx/0x72942cf7552e2c41b5ee9e93264b6e7644803ad0cddeebfe5e2258eab0910675) |
