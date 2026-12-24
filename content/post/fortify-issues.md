---
title: "Fortify SCA 踩雷心得"
date: 2026-12-24T21:42:24+08:00
tags: ["DevSecOps"]
---

我們公司內部要求使用 Fortify Static Code Analyzer 作為 SAST（Static Application Security Testing）工具
但這東西真的是問題一大堆
於是就想說把遇到的障礙紀錄下來，順便給其他有看到的人避雷用

<!--more-->

## Fortify Static Code Analyzer

[Fortify Static Code Analyzer](https://www.opentext.com/products/static-application-security-testing)，簡稱 Fortify SCA
近年其開發公司被 OpenText 收購後，正式名稱改為 OpenText™ Static Application Security Testing
但連他們自己的文件有時候都還是用 Fortify SAST、Fortify SCA 等稱呼

它是一個 [SAST（Static Application Security Testing）](https://zh.wikipedia.org/zh-tw/%E9%9D%9C%E6%85%8B%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F%E5%AE%89%E5%85%A8%E6%B8%AC%E8%A9%A6)工具
在不實際執行程式的情況下，靜態地掃描程式碼，檢查是否有安全性上的漏洞
很多資安合規規範都要求在軟體研發流程中導入這類工具

不太確定我們公司具體是在什麼時候要求內部全面採用 Fortify 的
原本的部門是使用自架 [SonarQube](https://www.sonarsource.com/products/sonarqube/)
用起來順很多，但聽說因為它有合規相關的問題，所以後續就都轉到 Fortify

## 使用上的問題

接觸它至少三年，感想是...有夠難用
除了操作上非常不方便外，掃描時還很常出問題，又很難除錯

這篇文章都先不討論「掃描出來的結果」，畢竟這個議題再討論下去就更發散了

### Silent Failures

Fortify SCA 的運作方式是先在 CI 機器上分析程式碼
再將分析結果上傳到自架的 Fortify 伺服器，由伺服器端呈現結果
（為了節省篇幅，這裡簡化了流程，實際上還可以細分好幾個步驟）

但 Fortify 伺服器的 web UI 主要只呈現上傳的 artifact 裡的分析結果
如果分析階段就出了問題，導致 artifact 不完整，web UI 幾乎看不出來
Findings 頁面會是空的、Status 會是「Complete」
只有點進一個很不起眼的按鈕，才會看到分析失敗的「warning」，還不是 error

再加上 CI 端 command line 工具的設計
預設只有某些種類的 error 會導致 exit code 為非 0（[官方文件](https://www.microfocus.com/documentation/fortify-static-code-analyzer-and-tools/2640/sast-ugd-html-26.4.1/fd3cecf13e04_exitcodes.html)）
實務上很常遇到明明從 log 都看到噴出 error message 了
但 exit code 都還是 0
導致 CI 很難偵測到問題

CI 流程看起來綠燈、web UI 看起來沒有錯誤
看起來一片祥和、R&D 不用做事、合規照過，大家都開心
直到有人點進 CI log 發現怎麼有一堆 error log

### 很難除錯

好了，看到 error log 了，總該來看怎麼解決吧
然後很常會看到 log 長這樣：

```log
Error: : Translator execution failed.  Please consult the Troubleshooting section of the User Manual.
Translator returned status 137:
<failure messages not generated>
```

一點用處都沒有的 log，而且要注意這時 exit code 還是 0 喔...

甚至很常連這個 error log 都沒有
但心血來潮加上 debug 和 verbose 相關參數後
又看到噴了一大堆「error」log
那它們到底是 error 還是 debug 的等級？

### 支援的程式語言版本落後

作為一個 SAST 工具
照理來說，在程式語言推出新版本後就應該盡快支援
尤其是像 Go 一個版本只支援一年，要避免 EoS 的話半年就要升版一次
SAST 工具如果沒跟上，會嚴重卡到內部升語言版本的時程

但 Fortify SCA 原本一年也才推出兩版
某次沒支援到新推出的語言版本，最快也要等半年才有機會支援
直到近一兩年才開始加快到一年 3～4 版

再加上 Fortify SCA 即使推出新版，也不一定會支援最新的語言版本
導致我們常常得多等幾個月才能升版

最慘的時候，甚至還有已經 EoS 了，Fortify SCA 才支援的情況
例如 Go 1.18 在 2022 年 3 月釋出、2023 年 3 月 EoS
但 Fortify 直到 2023 年 5 月才支援 Go 1.18（[官方文件](https://www.microfocus.com/documentation/fortify-static-code-analyzer-and-tools/2310/Fortify_Whats_New_23.1.0/index.htm#Content%2023.1.0/Fortify%20Static%20Code%20Analyzer.htm?TocPath=What's%2520New%2520in%2520Micro%2520Focus%2520Fortify%2520Software%252023.1.0%257C_____3)）

都已經 2026 年了，2 月釋出的 Go 1.26
Fortify 還是拖到 7 月才支援（[官方文件](https://www.microfocus.com/documentation/fortify-static-code-analyzer-and-tools/2630/sast-ugd-html-26.3.0/index.html#/ac573bdf54c6_change_log)）

### 系統資源需求

Fortify SCA 的系統資源需求高到有點誇張

根據[官方文件](https://www.microfocus.com/documentation/fortify-static-code-analyzer-and-tools/2640/sast-ugd-html-26.4.1/a4ad5abf950e_sca_hw.html)
以 Python 這類動態語言為例、規模「Small and simple」的專案
竟然就要求 8 CPU 核心 + 32 GB 記憶體
規模「Large and complex」的專案更是需要 32 CPU 核心 + 256 GB 記憶體

一般 CI 機器的預設規格根本沒這麼高
例如 GitHub 預設給 internal 和 private repository 的 runner
也才 2 CPU 核心 + 8 GB 的記憶體（[文件](https://docs.github.com/en/enterprise-cloud@latest/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for-internal-and-private-repositories)）
實際上跑下去很容易因為 OOM 炸掉機器，直接中斷
很常要開到 8 CPU 核心 + 32 GB 記憶體的 [larger runner](https://docs.github.com/en/enterprise-cloud@latest/actions/reference/runners/larger-runners)
換成更複雜的專案，根本不敢想

### 使用複雜度

最後就是...真的也很不好用

例如掃個 Python 專案，還要想辦法自己列出所有用到的 library 路徑
帶進 `-python-path` 給它才會動（[官方文件](https://www.microfocus.com/documentation/fortify-static-code-analyzer-and-tools/2630/sast-ugd-html-26.3.0/index.html#/ba7ace168149_python_cl_ex)）
沒帶，或是沒帶好的話又剛好會撞到 [Silent Failures](#silent-failures) 的問題
點進去 CI log 才會發現它根本掃不出東西

另外，Findings 管理、權限控管等功能也有一大堆 UX 上的問題，族繁不及備載

## 公司態度

這些問題，我都有回報給我們公司內負責的資安部門
甚至還有找 OpenText 那邊的 PM 過來跟我們討論
不太確定他們後來加快版本釋出速度，跟這場對談有沒有關係
但大部分問題都只用「我們會再內部討論」、「我們已經有在處理了」這類官腔帶過

資安部門也有評估 GitHub 的 [Code scanning](https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/code-scanning/code-scanning) 作為替代方案
我也有協助試用、評估、寫心得
但最後因為價格的關係，還是要求我們繼續使用 Fortify SCA ...
現在每過幾天都會有人撞到 Fortify SCA 相關問題
資安部門要一直派人幫忙處理

## 結論

公司採購 Fortify SCA 基本上也不是因為它真的能降低什麼資安風險
完全就是為了合規而隨便買一個便宜的 SAST 工具要大家用
實際上很難跑，甚至根本沒跑成功，但反正剛好有 [Silent Failures](#silent-failures) 的問題
看起來是綠燈就好了
就可以交給稽核公司打個勾

如果真的想要一套能用的 SAST 工具
真的不太需要考慮 Fortify SCA
