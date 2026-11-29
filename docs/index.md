---
layout: default
title: プライバシーポリシー / Privacy Policies
lang: ja
---

# SlimeFactory Games プライバシーポリシー / Privacy Policies

{% assign policies = site.pages | where_exp: "page", "page.app_id" %}
{% assign apps = policies | group_by: "app_id" | sort: "name" %}
{% if apps.size > 0 %}
## 作品別 / By app

<ul>
{% for app in apps %}
  {% assign ja = app.items | where: "lang", "ja" | first %}
  {% assign en = app.items | where: "lang", "en" | first %}
  <li>{{ ja.app_title | default: en.app_title | escape }} · {% if ja %}<a href="{{ ja.url | relative_url }}" hreflang="ja" lang="ja">日本語</a>{% endif %}{% if ja and en %} / {% endif %}{% if en %}<a href="{{ en.url | relative_url }}" hreflang="en" lang="en">English</a>{% endif %}</li>
{% endfor %}
</ul>
{% endif %}

## 既存のiOS版 / Existing iOS releases

| 作品 / App | 日本語 | English |
| --- | --- | --- |
| BAKUDAMA | [日本語版](https://github.com/SlimeFactoryGames/AppPrivacyPolicy_ja) | [English policy](https://github.com/SlimeFactoryGames/AppPrivacyPolicy_en) |
| ぷちぽん -PutitPon Unity ver- | [日本語版](https://github.com/SlimeFactoryGames/AppPrivacyPolicy_ja) | [English policy](https://github.com/SlimeFactoryGames/AppPrivacyPolicy_en) |

## 既存のAndroid向けポリシー / Earlier Android policy

[Android プライバシーポリシー（英語） / Android Privacy Policy (English)](https://github.com/SlimeFactoryGames/AndroidAppPrivacyPolicy_en)
