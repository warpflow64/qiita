---
title: IWNOC26 参加記：VLAN設計からBGP導入まで、論理チームで走り切った話
tags:
  - Network
  - noc
  - BGP
  - IWNOC26
  - イベント運営
private: true
updated_at: '2026-12-01T19:07:36+09:00'
id: 948a75e7d6904a8f9b34
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

先日、[Internet Week 2026](https://internetweek.jp/2026/) の会場ネットワークを構築・運用する **IWNOC26** に、L2/L3・Backbone（論理）チームとして参加してきました！
現地参加された皆さん、運営・NOC チームの皆さん、本当にお疲れ様でした！

半年ほど前に人生初めての大規模 NOC として参加した [クラウドネイティブ会議のNOCでやらかしたけど勉強になった話(論理チーム)](https://qiita.com/items/6c6bfc3269a337cb8840) では、HotStage（HS）に合流した時点でほぼ設定が終わっていた状態からの参戦で、現場でいろいろやらかしつつもめちゃくちゃ勉強させてもらいました。

そこから直近では [DN42に初めて登録してAS4242421679を運用してみた](https://qiita.com/items/af6dc6bda86bb0bcda9a) のように個人でも BGP 周りを触るようになり、今回の IWNOC26 では **事前設計から HotStage、会場設営、本番運用、撤収まで全工程にフル参加** しました。

結果として本番は大きなトラブルもなく安定稼働で走り切ることができ、「前回の NOC からちゃんと成長できてるな！」と実感できた最高の経験だったので、実際の構成図や写真も交えながら振り返りと次回への課題をまとめておこうと思います。

## 謝辞

> 本イベントには、[一般社団法人日本ネットワークインフォメーションセンター（JPNIC）](https://www.nic.ad.jp/) の学生支援を受けて参加しました。

学生の身として現地参加できる環境をご支援いただいた **JPNIC** の皆さま、そして会場ネットワークのトランジットをご提供くださった **HomeNOC（AS59105）** および **JPNIC（AS2515）** の皆さま、本当にありがとうございました！

そのほか機材・IX 接続・環境をご提供くださった技術スポンサーの皆さま、運営の皆さま、そして設計から撤収まで一緒に走り抜いてくれた NOC チームの先輩方・メンバーの皆さんにも心から感謝します！

---

# 今回のスケジュールと担当範囲

会場は両国の KFC Hall / Annex / 2nd で、NOC としての全体スケジュールはこんな感じでした。

- **9/18**: 1st NOC MTG
- **10/16**: 2nd NOC MTG
- **11/06**: 3rd NOC MTG
- **11/13 – 11/14**: HotStage（Build Test）
- **11/20**: 4th NOC MTG
- **11/24**: 会場設営日（Day 0）
- **11/25 – 11/27**: Internet Week 2026 本番（11/26 に Annex で IWNOC26 BoF 開催）

論理チーム（L2/L3・BB）として自分が主に手を動かしたのは以下の領域です。

- **IP 設計・アドレスプラン・VLAN 割り当て・構成図作成**
- **L2 スイッチ・VLAN・冗長化・セキュリティ**（トランク設計、Native VLAN、Address Locking 等）
- **ルーティング**（BGP / IPv6 / 上流ピアリング・内部 eBGP 設計など）

---

# ネットワーク構成の概要

今年の IWNOC26 では、JPNIC よりイベント用番号資源の一時割り当て（`AS17674`、`202.13.71.0/24`、`2001:d90::/32`）を受け、トランジット（JPNIC / HomeNOC）および IX（JCIX / ENTERNET IX）へ対外接続する構成を組みました。

![ネットワーク構成（概要）](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/topology-overview.png)

主な機器構成は以下の通りです。

- **VPN ルータ (`eps-vpn-01`)**: NEC IX2310（NURO ONU 配下で JPNIC / HomeNOC / JCIX 向けの EtherIP トンネルを終端）
- **BGP Speaker / コアルータ (`eps-rt-01`)**: Arista AWE-5510 × 1
- **L2 コア・エッジスイッチ**: Arista CCS-710P-16P × 7（`eps-l2-01` を頂点に各フロアへスター型接続、CloudVision によるクラウド管理）
- **IPv6-Mostly 用 PLAT / NAT64・NAPT44 ルータ (`eps-rt-02`)**: VyOS
- **ENTERNET IX 中継 (`eps-rt-03`)**: VyOS（NURO 回線上の WireGuard 経由）
- **Wi-Fi 7 AP**: Arista C-460（全台 Wi-Fi 7 対応）

全体構成図（11/25 本番初日版）がこちらです。3F EPS を中心に、Annex / Hall / Foyer / NOC / 2nd の各スイッチへ展開し、NOC ブース側に Proxmox 3 ノード（DNS Unbound / DHCP Kea / RPKI Cache Routinator / syslog 等）や Zabbix アプライアンス、SEIKO タイムサーバ（TS-2560）を収容しています。

![IWNOC26 全体構成図（11/25版）](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/topology-20261125.png)

また、今年の会場ネットワークでは以下の技術的な取り組みも行われました。

- **IPv6-Mostly をメインゲスト回線として提供**：DHCP IPv6-Only Preferred Option と RA による PREF64（`64:ff9b::/96`）通知を採用（DNS64 は不使用！！）。11/26 時点で接続端末の約 65%（250 / 384 台）が IPv6 のみで動作！
- **不正 RA・偽 DHCP 対策**：L2 スイッチ側の **IP Address Locking** と AP 側の **L2TIF**（有線側にトラフィックを流して端末間通信を禁止）を併用。会期中（11/26 13:50 時点）には実際に **不正 RA 280 件・不正ルータリダイレクト 269 件** を検知・防御していました。
- **実験ネットワークと経路検証**：RPKI ROV をかけず Invalid 経路を体験できる `iw2026_ROV_Invalid` や、NAT64 すらない純粋な `iw2026_IPv6Only` の提供に加え、ASPA を用いた経路検証（ASPV）の観測も実施しました。

不正 RA がここまで出るって相当治安が悪いネットワークですよねww

---

# 事前設計：初めてのゼロからの設計と VLAN の沼

前回のクラウドネイティブ会議 NOC では、自分が HS に合流した時点ですでにほとんどの設定が終わっており、既存コンフィグを参考にパラメータを変えて投入する、という関わり方が中心でした。

それに比べて今回は、**事前設計の段階からガッツリ参加**しました。
チームメンバーそれぞれが VLAN・アドレス設計案を持ち寄って統合していく進め方になり、自分もゼロから設計案を書き起こしました。

- **採番ルールの統一**
  - IPv4 セグメント：`10.<VLAN ID>.0.0/16`（Transit のみ `/24`）
  - IPv6 セグメント：`2001:d90:<VLAN ID>::/64`
  - GW は `.1` / `::1`、ルータのホスト部は VLAN ID に揃える
- **用途別の VLAN 分割**
  - `VLAN 10`（Global IP）
  - `VLAN 15`（NURO）
  - `VLAN 20`（MGMT）
  - `VLAN 30`（メインゲスト：IPv6-Mostly / OpenRoaming・eduroam・cityroam）
  - `VLAN 50`（RPKI-Invalid）
  - `VLAN 60`（v6-only）
  - `VLAN 100`（ルータ間 BGP 用 Transit）
  - `VLAN 110`（Server）
- **L2 ポート設計・セキュリティ**
  - スイッチ間は全 VLAN を Trunk で渡し、未使用ポートはすべてシャットダウン
  - AP 接続ポートは MGMT（VLAN 20）を Native、ゲスト・実験系 VLAN を Tagged で収容
  - ゲスト系 VLAN から MGMT / Server へのアクセス制御（ACL）やエッジスイッチでの Address Locking 適用

ただ、実際にゼロから設計してみると想像以上に難しく、複数人の設計案の統合や Server チーム・AP チームとの要件すり合わせを進めていく中で、**VLAN 設計などをかなり頑張って詰めていたものの、HS ギリギリまで設計がなかなか固まりきらない** という状態になってしまいました。
(メインを完全にIPv6-Mostlyで行くのか、v4-onlyの構成で行くのか、今回はOpenRoamingなどがあったためログ取りも含めて話し合っていたので要件がなかなか固まりきらなかったです。。。)

---

# HotStage (HS)：ギリギリで決めた BGP 動的ルーティングと火入れ

そして迎えた 11/13–14 の HotStage！
届いた Arista CCS-710P-16P などの機材を開梱・受け入れ検査しながら、一気に組み上げていきました。

![HotStageで開梱した Arista CCS-710P-16P](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/hs-arista-switch.jpg)

ちなみに HS 1 日目（11/13）時点の VLAN 構成図がこちらです。まだローミング用の VLAN 40 が点線になっていたり、`eps-rt-02`（VyOS）との接続も VLAN 10 / 20 / 30 / 40 ベースで試行錯誤していた様子が見て取れます。

![HS 1日目（11/13）時点の VLAN 構成図](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/vlan-20261113.png)

このように HS ギリギリまで設計を詰め切れていない部分が残っていたのですが、ここで大きな意思決定をしました。
それが、**「ギリギリになって BGP を使った動的ルーティングでアドレス・経路を管理する」** という方針への収束です。

### BGP による内部経路・アドレス管理の設計

コアルータの AWE（`AS17674`）と配下のルータ（IPv6-Mostly 担当の VyOS `eps-rt-02` など）の間を、ルータ間専用の **Transit VLAN（VLAN 100）** 上で **eBGP** 接続する設計にしました。

```mermaid
flowchart LR
    Upstream["上流 Transit / IX<br/>202.13.71.0/24<br/>2001:d90::/32"]
    AWE["eps-rt-01 (Arista AWE-5510)<br/>AS17674<br/>VLAN 100: 10.100.0.1 / 2001:d90:100::1"]
    VyOS["eps-rt-02 (VyOS / mostly)<br/>AS65030 (Private AS: 650+VLAN ID)<br/>VLAN 100: 10.100.0.30 / 2001:d90:100::30"]

    Upstream <-->|eBGP| AWE
    AWE -->|"default (0.0.0.0/0, ::/0)"| VyOS
    VyOS -->|"NAT64: 202.13.71.128/25<br/>NAPT44: 202.13.71.32/27<br/>IPv6: 2001:d90:30::/48 + Loopback"| AWE
```

- **Private AS の採番ルール**：`650<VLAN ID>`（例：VLAN 30 担当の `eps-rt-02` は `AS65030`）
- **AWE → `eps-rt-02`**：デフォルトルート（`0.0.0.0/0`, `::/0`）のみを広報
- **`eps-rt-02` → AWE**：
  - IPv4：NAT64 プール（`202.13.71.128/25`）、NAPT44 プール（`202.13.71.32/27`）、ループバック
  - IPv6：`2001:d90:30::/48`、NAT64 Well-Known Prefix（`64:ff9b::/96`）、ループバック
- **フィルタと集約**：AWE 側で受信プレフィックスを完全一致でフィルタしつつ、上流へは集約ブロック（`202.13.71.0/24`、`2001:d90::/32`）のみを広告し、`64:ff9b::/96` やループバック・Transit 経路は外に出さない

VLAN や静的経路だけで全部を管理しようとすると、NAT プールやセグメントの変更が入るたびに複数機器の設定を整合性を保ちながら手直しする必要があり辛くなりますが、eBGP で経路・アドレスを動的にやり取りする形にしたことで見通しがグッと良くなりました。
(ギリギリまでここも設計が固まらず 3rd NOC MTG で実験的な構成だけどやりたいと無理を言ってやらせてもらいましたww)

HS ではそのまま機材の火入れを行い、BGP の経路交換・L2 の VLAN 疎通・Address Locking の挙動を一通り検証して、現場に持ち込める状態まで仕上げました。

---

# 会場設営：いよいよ現場へ

11/24 は会場設営日（Day 0）。
KFC Hall / Annex / 2nd の各フロアや 3F EPS 室へ機材を搬入し、L1 チーム・AP チームと連携しながら配線・養生・疎通確認を進めていきました。
HS では JPNIC や HomeNOC などのトランジットとの peer が上がらず実はインターネットには出られていないという状況だったのですが、無事に Day 0 でインターネットとの疎通まで取れました！

![Day0 会場でのケーブル配線・養生作業](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/day0-cabling.jpg)

前回は「自分が設計していない構成」に対して現場でトラブル対応をしていたので、何か起きるたびに構成を追い直すのに~~必死でした~~お祭り状態でした。
今回は **自分の手で設計して HS で検証までやり切った構成** だったので、「どの VLAN がどこを通って、BGP でどの経路が流れているか」が頭に入っている状態で現場に立てたのが全然違いました。

この安心感は、設計段階からフル参加したからこそ得られたものだなと思います。

---

# 本番運用：大きなトラブルなく安定稼働！

そして迎えた 11/25 – 11/27 の本番 3 日間！
NOC 部屋には Zabbix Enterprise Appliance、SEIKO タイムサーバ（TS-2560）、スイッチ群、そして正常稼働を緑色に光らせて見守る警子ちゃんなどがずらっと並びました。

![NOC部屋の機材群（Zabbix・SEIKO TS-2560・スイッチ・警子ちゃん）](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/noc-equipment.jpg)

初日（11/25）だけでも **最大下り 170 Mbps（合計 347.8 GB）、最大上り 50 Mbps（合計 79.4 GB）** のトラフィックが流れ、Wi-Fi 最大同時接続台数は 399 クライアントを記録しました。

![初日（11/25）の下りトラフィック推移](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/traffic-down.png)

![初日（11/25）の上りトラフィック推移](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/traffic-up.png)

監視画面もめちゃくちゃカッコよくて、Zabbix のダッシュボードでは全機器がオールグリーン（応答 0.12ms〜0.48ms）、さらに NetBox / Zabbix 連携の **shumoku** で 3F EPS から各フロアのスイッチ・AP までのライブトポロジが一目で可視化されていました。

![Zabbix 統合監視ダッシュボード（全機器オールグリーン）](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/zabbix-dashboard.png)

![shumoku による会場ネットワークのライブトポロジ可視化](https://raw.githubusercontent.com/warpflow64/qiita/main/img/iwnoc26/shumoku-topology.png)

前回は本番 1 日目から通信不安定やら自分の STP やらかしやらで冷や汗をかきまくりでしたが……
今回の IWNOC26 はなんと、**大きなトラブルもなく安定稼働で走り切ることができました！！**

11/26 には Annex で IWNOC26 BoF も開催され、会場ネットワークの裏側や IPv6-Mostly・不正 RA 対策・RPKI / ASPA の取り組みなどを参加者の皆さんと共有する場もありました。

「大きな障害を出さずに、参加者の皆さんが当たり前にネットワークを使える状態を維持し続けられた」というのは、NOC として何よりの成果です。
前回は「やらかして学ぶ」フェーズだったのが、今回は「ちゃんと設計・検証して安定稼働させる」フェーズを経験できたのが本当に嬉しかったです。

---

# 撤収・振り返り：前回 NOC からの成長と、次回の課題

本番終了後はみんなで撤収作業を完了し、IWNOC26 の全工程を完走しました！

最後に、今回の参加を通して感じた **成長ポイント** と **次回に向けた課題** を整理しておきます。

## 前回の NOC から成長を実感したこと

1. **事前設計・IP/VLAN 設計からフル参加できたこと**
   - 前回はすでに組まれた設定を触るところからのスタートでしたが、今回はゼロからの設計案作成・採番ルール整理・検証・設営・本番・撤収まで一気通貫でやり切れました。
2. **BGP などのルーティングや L2 設計を自分の手で構築できたこと**
   - VLAN や L2 セキュリティ（Address Locking 等）だけでなく、Transit VLAN 上の eBGP で NAT64/NAPT44 プールや IPv6 プレフィックスを動的に管理する構成まで実戦投入できたのは大きな自信になりました。

## 次回に向けた課題：設計を固めるタイミングと方針決定

今回、本番自体は安定稼働できたものの、明確な反省・課題も見えました。

それは、**「VLAN 設計などを頑張って詰めていたものの、HS ギリギリまで設計が固まりきらず、直前になって BGP で動的ルーティングを使ってアドレス管理する方針を決めた」** という点です。

結果的にうまく回ったとはいえ、HS 直前に大きな方針決定をすると、検証に割ける時間や他チーム（Server チームや AP チームなど）とのすり合わせの余裕がどうしても削られてしまいます。

次回に向けては、

- 早い段階で「どこを L2（VLAN）で収容し、どこから L3（BGP 等の動的ルーティング）でアドレス・経路管理するか」のアーキテクチャ方針を先に握る
- 細かい VLAN 割り当てに入る前に全体のアドレス管理方針をフィックスさせ、HS はあくまで「検証と仕上げ」に集中できるスケジュール感を作る

という進め方を意識したいです！

---

# おわりに

前回のクラウドネイティブ会議 NOC から約半年、IWNOC26 に論理チームとしてフル参加できたことで、自分の中で大きなステップアップを実感できました。

設計が固まらなくて頭を抱えた時間も含めて、ゼロからネットワークを作り上げて本番を安定稼働させられた達成感は格別です。
改めて、一緒に戦ってくれた NOC チームの皆さん、運営・関係者の皆さん、本当にありがとうございました！

次の NOC ではさらに一段上の設計力・推進力を持って挑めるように、引き続きネットワークの勉強と実験を続けていこうと思います！

追記: なぜか写真フォルダが飲み会の思い出でいっぱいで2次会や3次会の写真で埋め尽くされていて記事を書くのがすごく大変でした・・・
