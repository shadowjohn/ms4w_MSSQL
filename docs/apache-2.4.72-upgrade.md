# Apache 2.4.72 更新（2026-12-11）

以 v2026.11.20（2918131）為基準，更新工作樹中的 Apache Windows x64 執行環境。對應發行版為 [v2026.12.11](releases/v2026.12.11.md)；正式機部署須另行操作與驗收。

## 來源與範圍

- Apache：2.4.71 → 2.4.72，Apache Lounge VS18，套件日期 2026-12-09、執行檔 build 2026-12-08。
- OpenSSL：3.5.9 → 3.5.10；Expat：2.10.0 → 2.11.0。
- ModSecurity：維持 2.9.15，換成 2026-12-05 的依賴重編版本；供應商說明已啟用 REQUEST_EARLY。原本未啟用的模組仍未啟用。
- curl 8.23.0、nghttp2 1.71.0、Brotli 1.2.1、mod_fcgid 2.3.10、mod_xsendfile 1.0-P1 與 VC runtime 14.52.37029.0 維持原版本。
- PHP 8.3 最新仍為 8.3.37，官方 Windows TS x64 ZIP SHA256 與既有套件相同，PHP、重編的 SQLite extensions、SQLSRV、GIS 依賴與設定未替換。

Apache ZIP：[httpd-2.4.72-261209-Win64-VS18.zip](https://www.apachelounge.com/download/VS18/binaries/httpd-2.4.72-261209-Win64-VS18.zip)。SHA256 `12940ba85884332b3cbf6c0e3b03dd74819087df6bc42032b4105b7d847c61a2`，已與 [供應商 checksum](https://www.apachelounge.com/download/VS18/binaries/httpd-2.4.72-261209-Win64-VS18.zip.txt) 核對。

ModSecurity ZIP：[mod_security-2.9.15-win64-VS18.zip](https://www.apachelounge.com/download/VS18/modules/mod_security-2.9.15-win64-VS18.zip)。SHA256 `14b98be47604d760065e031f7059691aadd0dadadf8034100b560cb042c54c85`，來源為供應商 HTTPS 下載，雜湊為本機計算；下載頁未提供可直接核對的獨立 checksum，不宣稱已驗證供應商簽章。[重編公告](https://www.apachelounge.com/viewtopic.php?t=9404)

[Apache 官方公告](https://httpd.apache.org/download.cgi)於 2026-12-09 發布 2.4.72；[安全公告](https://httpd.apache.org/security/vulnerabilities_24.html)列出本版修正 14 個 CVE，包括 HTTP/2／SSL 的記憶體錯誤、拒絕服務與存取控制問題。個別漏洞是否暴露仍取決於主機設定；本次未執行漏洞利用程式，也未更動原有 HTTP/2／SSL 啟用狀態。完整 CVE 與來源雜湊記錄於 `ms4w_MSSQL/APACHE_RUNTIME.json`。

[PHP 8.3 官方下載頁](https://www.php.net/downloads.php?os=windows&osvariant=windows-downloads&version=8.3)核對日期為 2026-12-11；本次不跨升 PHP 主要／次要版本。

## 部署（由 v2026.11.20 升級）

先停止目標 Apache 並備份，將本次變更的 `Apache/bin`、`Apache/modules` 檔案及根目錄 `APACHE_RUNTIME.json` 同步上去，再做設定檢查與啟動驗證。此次共替換 171 個 payload 檔案，沒有新增或移除 runtime 檔案。

若以資料夾同步，採覆蓋更新並保留主機額外檔案；不要以清空／鏡像刪除方式套用 Apache Lounge 原始 ZIP。`bin/yajl.dll` 與 `modules/mod_security2.so` 必須來自同一個重編套件。授權與 NOTICE 仍納入 Apache manifest 核對，本次內容未變。

保留正式機的 `Apache/conf`、憑證、站台、`Apache/php`、`Apache/cgi-bin` 與 GIS 資料。此次不需要覆蓋 PHP 或更新 VC runtime；從較早版本升級須另比對先前版本清單，不能直接套用本段的差異範圍。

## 本機驗證與回復

候選套件及套用後目錄均以臨時 loopback Apache 驗證 TLS／HTTP/2 協商、內容雜湊、18 次平行請求、Brotli、PHP FastCGI 8.3.37、SQLite 3.54.1／SpatiaLite 5.1.0／RTree、SQLSRV extension 載入、X-Sendfile、ModSecurity 放行／403、404 與 MapServer CGI 初始化。

執行 `scripts/Test-Runtime.ps1` 驗證主要工具；原始 Apache 設定另執行 `httpd -t`。核對 Apache manifest 全部 190 個 payload、PHP／VC manifests 與 442 個保留檔案，確認設定及其他 runtime 未被替換。

本機測試不代表真實 MSSQL、IIS、使用者站台或 production 驗收。此次 PHP CLI／FastCGI 在本機可執行；未調整 Apex One 規則，不推定先前封鎖解除的原因。

本機可回復備份與檢查結果存於已忽略的 `artifacts/update-2026-12-11/`，包含 `backup-index.json`、`backup/`、`copy-plan.json`、`candidate-web/report.json`、`installed-web/report.json` 與最終檢查摘要。回復時只還原清單內實際變更檔案及原 `APACHE_RUNTIME.json`，保留其他檔案。
