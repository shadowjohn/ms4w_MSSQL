# PHP 8.3.38 更新與 SQLite GIS 重編

2026-12-18 將 v2026.12.11 基線的 PHP 8.3.37 更新至 **8.3.38 TS x64 VS16**，沿用 API20230831。Apache 維持 2.4.72。本次更新收錄於 [v2026.12.21](releases/v2026.12.21.md)。

## 變更與相容性

- [PHP 8.3.38 官方變更紀錄](https://www.php.net/ChangeLog-8.php#8.3.38)於 2026-12-17 公布 Apache 模組、Core、Date、MySQLnd、OPcache、Session、SOAP 及字元集處理等修正。各項影響取決於實際 SAPI、模組與設定。隨附的 Apache 設定使用 mod_fcgid 與 php-cgi.exe。
- 81 個清冊檔案中變更 69 個，包含 67 個官方檔案，以及兩個使用同版 source 和 development pack 重編的 SQLite DLL。依原套件範圍排除未使用的 OCI 擴充。
- PHP 的 cURL 擴充回報 libcurl 8.24.0，Apache 目錄的 curl.exe 仍是 8.23.0。PHP 測得 Brotli 1.2.1、libzip 1.12.1、zlib 1.4。上游 SBOM 描述官方輸入，重編的 SQLite 擴充與保留元件另見 `PHP_RUNTIME.json`。
- SQLite 維持 3.54.1 靜態連結，保留 PDO 載入 SpatiaLite、open_basedir authorizer 和 RTree。SQLSRV 與 PDO_SQLSRV 維持 5.12.0+17729。

## 來源與重編

三個 PHP ZIP 已依 [Windows release index](https://downloads.php.net/~windows/releases/releases.json) 核對 SHA-256，並以 [Windows 8.3 下載頁](https://www.php.net/downloads.php?os=windows&osvariant=windows-downloads&version=8.3) 核對 TS x64 套件。

| 輸入 | SHA-256 |
| --- | --- |
| [Windows TS x64 VS16](https://downloads.php.net/~windows/releases/php-8.3.38-Win32-vs16-x64.zip) | `302f54e27d56df546f88ed684263d0197a5c2aa091fa09499125058a06d047a7` |
| [原始碼](https://downloads.php.net/~windows/releases/php-8.3.38-src.zip) | `7dab93e1e3e7ad1a650e5ac48c72eab28ed72d6dfd56aae8289c0fdf819827bc` |
| [開發套件](https://downloads.php.net/~windows/releases/php-devel-pack-8.3.38-Win32-vs16-x64.zip) | `e5c53a3df9a7f1d13d043ba0ede4ee05c909ea6a15d9b00c6f33c58b91f8b8be` |

[SQLite 3.54.1 原始碼](https://www.sqlite.org/2026/sqlite-amalgamation-3540100.zip) 沿用既有套件，已重驗 SHA3-256 為 `92281c86e2957f9b9305890f9ac04204caa7b677cc868dc326d942689df28e30`。

在 repo 根目錄使用 VS2019 14.29 x64 工具與 Windows SDK 10.0.26100.0，明確指定 PHP 版本及新的輸出目錄。

```powershell
./scripts/Build-PhpSqliteExtensions.ps1 `
  -PhpVersion 8.3.38 `
  -PhpSource '<PHP 8.3.38 source root>' `
  -PhpDevel '<php-8.3.38-devel-vs16-x64>' `
  -SqliteSource '<sqlite-amalgamation-3540100>' `
  -CompilerRoot '<VS2019 VC/Tools/MSVC/14.29.x>' `
  -OutputDirectory '<new build directory>'
```

本次使用 MSVC 19.29.30159。自製 DLL 的 SHA-256 如下，重編時間戳可能影響下次產物的雜湊。

| 檔案 | SHA-256 |
| --- | --- |
| `php_pdo_sqlite.dll` | `066336dd94b95be3feeafad6a85132dd4482533e220c62f798b38d68d55eaf29` |
| `php_sqlite3.dll` | `370599873b557681f02f7c3602d5401101db25b527d83ef2ef6299aed544f6d1` |

## 由 v2026.12.11 部署與回復

1. 確認使用相同 PHP 基線，備份待換檔案及原清冊。安排使用這份 PHP 的站台與背景工作暫停取用，確認 PHP 程序和每分鐘啟動的工作已釋放檔案。
2. 以 MS4W 根目錄為基準，更新 `Apache/php` 內 69 個差異檔案及根目錄 `PHP_RUNTIME.json`。使用本專案重編的兩個 SQLite DLL，保留目標主機的 php.ini、憑證、OpenSSL 設定、SQLSRV、VC 與額外 GIS 檔案。勿直接用官方 ZIP 覆蓋客製擴充。
3. 核對清冊、PHP 版本、擴充載入與 `httpd -t`，再恢復站台和排程。於實際 Web SAPI 驗收 RTree、SpatiaLite、圖台與資料庫功能。若須回復，先讓相同服務與背景工作釋放檔案，再一併還原原版 PHP 檔案及原清冊。

## 本機驗證

候選與安裝後的 CLI 各通過 10 項，包含 CA 驗證、Session、壓縮格式與錯誤輸入。記憶體 GIS 各通過 27 項，涵蓋 RTree、SpatiaLite 幾何與空間索引的新增、修改與刪除。載入的 PHP 模組清單與升級前相同。

候選的首次 FastCGI 請求超過 20 秒。相同時限下重測與安裝後的隔離 Web 檢查均通過 16 項，涵蓋 TLS／HTTP/2、Brotli、FastCGI、MapServer CGI、ModSecurity、X-Sendfile 與 404。首次逾時原因未確認。主要工具 8 項通過，原 Apache 設定為 `Syntax OK`。測試未連線真實 MSSQL，尚未驗收 IIS 站台與正式機。
