# Changho Park

Backend engineer and former Tech Lead in Tokyo. I build high-throughput, low-latency data systems and real-time APIs, mostly in Go.
Open to Tech Lead and backend roles, hybrid or remote.

東京のバックエンドエンジニアです（元テックリード）。Goによる高負荷・低レイテンシなデータ処理とリアルタイムAPIを得意としています。
テックリード／バックエンドの新しい機会を歓迎します（ハイブリッド・リモート可）。

**[Profile](https://rikiisworking.github.io/)** · **[プロフィール（日本語）](https://rikiisworking.github.io/ja/)** · **[Resume (PDF)](https://rikiisworking.github.io/resource/resume_ChanghoPark.pdf)** · **[職務経歴書（PDF）](https://rikiisworking.github.io/resource/shokumukeirekisho_ParkChangho.pdf)** · [LinkedIn](https://www.linkedin.com/in/changho-park-25b0b8225/)

### Results

- **API response: ~5 s → 700–800 ms.** Traced the delay to lock contention, then added a concurrent data structure and caching.
- **Pipeline latency: 5–10 min → 5–10 s.** Batched and compressed messages, and fixed a bandwidth limit with the infra engineer.
- **Price updates: 15 s → 400 ms.** Moved price aggregation off the blockchain, with nodes talking over libp2p and electing a leader using Raft.
- **Memory use: down to ~30%.** Proposed and carried out a Node.js → Go migration, which led to my becoming Tech Lead of a 3-person team.

The full accounts, with trade-offs: **[Engineering stories](https://rikiisworking.github.io/stories.html)**

<details>
<summary><b>主な実績（日本語）</b></summary>

- **API応答時間：約5秒 → 700〜800ms。** ロック競合を突き止め、並行アクセス向けのデータ構造とキャッシュを導入。
- **パイプライン遅延：5〜10分 → 5〜10秒。** 一括送信と圧縮に加え、インフラエンジニアと連携して帯域幅の上限設定を見直し。
- **価格の更新間隔：15秒 → 400ms。** 集約処理をオフチェーン化し、libp2pによるノード間通信とRaftによるリーダー選出を採用。
- **メモリ使用量：約30%に削減。** Node.jsからGoへの移行を自ら提案・実施し、3名のチームのテックリードに就任。

詳しくは[開発ストーリー](https://rikiisworking.github.io/stories.html)をご覧ください。

</details>

### Experience

- **Ubicom Holdings**, Software Engineer (Jul 2026 – present): AWS Glue pipelines (PySpark, SQL) that load SAP data into Aurora PostgreSQL and Redshift. Built or fixed 32+ jobs.
- **Bisonai**, Tech Lead on Orakl Network and Backend Engineer on Datamaxi+ (Oct 2023 – Jan 2026): real-time market data from 15+ services and 5,000+ trading pairs, in Go.

Software engineer since 2018. [Earlier roles](https://rikiisworking.github.io/)

### Work you can read

- **[Orakl Network](https://github.com/Bisonai/orakl)**: a price oracle where I was Tech Lead. My [890 commits](https://github.com/Bisonai/orakl/commits/master/?author=148735107%2Bnick-bisonai%40users.noreply.github.com) are under "Nick", a work account that no longer exists. Good places to start: [leader election](https://github.com/Bisonai/orakl/blob/master/node/pkg/raft/raft.go) and [node communication](https://github.com/Bisonai/orakl/tree/master/node/pkg/libp2p).
- **[miner](https://github.com/rikiisworking/miner)**: photograph a page of a Japanese novel, tap the words you don't know, and export them as Markdown. Runs on a home PC, used from a phone. Go, HTMX.
- **[fsearch](https://github.com/rikiisworking/fsearch)**: a concurrent, grep-style search tool, up to 2.8× faster than GNU grep in [my benchmark](https://github.com/rikiisworking/fsearch#benchmark). Built with an AI coding agent; I reviewed every plan and diff. Go.

### Skills

- **Languages:** Go (primary), Python, SQL, TypeScript
- **Data:** PySpark, AWS Glue, NATS, Protobuf, PostgreSQL, Redshift, Redis, ClickHouse
- **Infrastructure:** AWS, Docker, Terraform, Prometheus, Grafana, nginx, GitHub Actions
- **Certification:** [Claude Certified Architect – Foundations](https://www.credly.com/badges/03ea4329-d5ae-493c-976f-b0c7bbf6c178/public_url)
- **Spoken:** Japanese (business, JLPT N2) · English (business, IELTS 7.5) · Korean (native)
- **Work status:** Japan work visa, valid until 2031
