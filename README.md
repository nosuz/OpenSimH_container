# OpenSimH

これは、[OpenSimH](https://opensimh.org/)を使用するための開発コンテナ(devcontainer)です。

Ubuntuには、simhのパッケージが存在しますが、OpenSimHとは異なるソースから作成されています。そのため、[NetBSD SIMH HOW-TO](https://www.netbsd.org/ports/vax/emulator-howto.html)の手順では、NetBSD/vaxをインストールすることができませんでした。そこで、OpenSimHをソースコードからビルドして使用できるコンテナを作成しました。

## Targets

OpenSimHのターゲットは、VAX11の他に次のターゲット・コマンドが使用可能です。

- 3b2
- 3b2-700
- alpha
- altair
- altairz80
- b5500
- besm6
- cdc1700
- eclipse
- gri
- h316
- hp2100
- hp3000
- i1401
- i1620
- i650
- i701
- i7010
- i704
- i7070
- i7080
- i7090
- i7094
- ibm1130
- id16
- id32
- imlac
- infoserver100
- infoserver1000
- infoserver150vxt
- intel-mds
- lgp
- linc
- microvax1
- microvax2
- microvax2000
- microvax3100
- microvax3100e
- microvax3100m80
- microvax3900
- nd100
- nova
- pdp1
- pdp10
- pdp10-ka
- pdp10-ki
- pdp10-kl
- pdp10-ks
- pdp11
- pdp15
- pdp4
- pdp6
- pdp7
- pdp8
- pdp9
- pdq3
- rtvax1000
- s3
- sage
- scelbi
- sds
- sel32
- sigma
- ssem
- swtp6800mp-a
- swtp6800mp-a2
- tt2500
- tx-0
- uc15
- vax
- vax730
- vax750
- vax780
- vax8200
- vax8600
- vaxstation3100m30
- vaxstation3100m38
- vaxstation3100m76
- vaxstation4000m60
- vaxstation4000vlc

## NetBSD/vax

NetBSDをインストールする手順は、[NetBSD SIMH HOW-TO](https://www.netbsd.org/ports/vax/emulator-howto.html)に書かれています。簡単にまとめると次のとおりです。

1. ISOイメージファイルをダウンロードする。
2. ダウンロードしたイメージから起動して、NetBSDをインストールする。
3. 初期設定を必要に応じて変更する。'root'のパスワード設定や、一般ユーザの作成など。

### ISOイメージ

ISOイメージファイルは、[NetBSD-10.1-vax](https://cdn.netbsd.org/pub/NetBSD/images/10.1/NetBSD-10.1-vax.iso)をダウンロードします。

### インストーラの起動

```bash
vax install.ini
```

VAX11のモニタープロンプト`>>>`が表示されたら、ブートデバイスを指定します。

```
>>> set boot dua0
>>> boot dua1
```

後は、sysinstに従ってインストールを進めます。

## 制限事項

- ネットワークを使用できません。
