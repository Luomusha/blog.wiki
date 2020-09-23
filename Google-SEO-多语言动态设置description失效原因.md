# Google SEO 多语言动态设置description失效原因

记录一下特殊的SEO问题。

## 背景

曾有幸参与了[Stylehint](https://www.stylehint.com)的网站建设和SEO工作。
网站上线后流量顺利逐步提升。

有一天忽然出现了这样一个奇怪的SEO问题，搜索引擎爬取到的网站信息，缺失了动态字段。

![GoogleSEOJP](assets/google_seo_ja.png)

![GoogleSEOJP](assets/google_seo_en.png)

## 问题描述

 - 网站采用nextjs渲染
 - 网站有国际化。国际化路基大概/us/en,/jp/ja这样的路径设计
 - 网站的description为动态设置。“You can search for , , , , , and more UNIQLO and GU store staff post their outfits everyday”，其中逗号部分是动态设置的，从api获取的关键词，拼成的一句话。其他语言同理。
 - SEO问题表现为，分别设置google搜索日语和英语，其中一个有，一个没有。如英文的description有“You can search for #stylehintpartner, #uniqlo_newarrivals, #womensfashion, ...”日语没有“ 、、、、など最新トレンドから着こなしを発見することができます。”，或者反过来日语有英语没有。

## 问题排查

 - 项目为了SEO优化，采用了prerender技术。专门为useragent为google的爬虫专门设置了渲染服务。一开始以为是prerender引擎处的问题。后来排除。
 - 怀疑过网速原因，怀疑api响应超时，导致爬虫没有爬取到相关信息。服务器性能非常棒，网络响应速度也很快。后来排除。

