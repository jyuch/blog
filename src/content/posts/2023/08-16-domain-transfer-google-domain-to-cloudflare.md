---
title: ドメインをGoogle DomainからCloudflareに移管したお話
description: GoogleがGoogle DomainsをSquarespaceに売却したことを受けて、このブログのjyuch.devドメインをCloudflare Registrarへ移管したお知らせです。Cloudflareが.devに対応したタイミングで行った移管の経緯と、年間の維持費についても簡単に紹介します。
date: 2023-08-16
lastModified: 2023-08-16
tags:
  - poem
---

## はじめに

このエントリが公開されているということは、すでに`jyuch.dev`ドメインはGoogle DomainからCloudflareに移管されているということになります。

皆さんご存じの通り~~サービスのやめ癖がひどい~~Googleさんがドメイン事業をSquarespaceに売却してしまい、ドメイン維持費が倍近くなってしまったのでCloudflareにドメインを移管しました。

ドメイン事業の売却自体は随分と前からアナウンスされていたのですが、Cloudflareが`.dev`TLDをサポートしたのが最近だったので移管が今更になってしまったという感じです。

## 移管

移管の作業自体はググればいくらでも出てくるので割愛します。

あくまでもドメインレジストラの移管とDNSを移行しただけなので、TLSの終端やプロキシなどのCloudflareさんのCDNサービスへの切り替えとかは一切していません。

## おわりに

Cloudflareさんのドメイン維持費は年間$10なので、日本円は為替によって若干変わります。

決済時に異常な円安になっていないことを共に祈りましょう。

おわり
