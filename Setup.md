本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

## 建立翻譯設定檔

### 來源

<b style="font-weight:normal;" id="docs-internal-guid-57e1ba82-7fff-125d-5863-dc19f44deaf0"><div dir="ltr" style="margin-left:0pt;" align="left">
來源 | https://github.com/nextcloud/desktop
-- | --
分支(branch) | master
提交(commit) | 14c03bf76f1dca94bcd080c5dfc5d5f4a15ff7d2
版本 | 3.12.0
日期 | 2023/12/05
</div></b>

### Weblate 元件 
<b style="font-weight:normal;" id="docs-internal-guid-6d4c264d-7fff-716d-c371-8263b64738d2"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | desktop
-- | --
檔案格式 | QT Linguist 翻譯檔
檔案遮罩 | translations/client_*.ts
單語言的基底語言檔 | translations/client_en_GB.ts
語言篩選 | ^(zh_TW)$
</div></b>

### 建立Demo測試
環境：Ubuntu 22.04
工具：
OpenSSL 1.1.x
QtKeychain (https://github.com/frankosterfeld/qtkeychain)
Qt 5.15 (這邊安裝5.15.2)
zlib
CMake
A C++14 compiler

安裝相關依賴與工具
```
安裝qt5 => https://www.qt.io/download-qt-installer =>選擇 第一個Custom installation => 
在select components畫面，勾選Archive，其他兩個Prview跟Lastest support release要去掉=>按filter
不勾選6.x版(要取消)，選取5.15.2版進行安裝=>開始安裝。

用qt5 開啟 CMakeLists.txt =>基本上看缺甚麼就裝甚麼。
```
```
sudo apt install git
sudo apt install cmake openssl
sudo apt install zlib1g-dev
sudo apt install PkgConfig
sudo apt-get install pkg-config
sudo apt-get install libqt5websockets5-dev
sudo apt-get install qt5keychain-dev
sudo apt-get install sqlite3
sudo apt-get install libkf5archive-dev
sudo apt-get install inkscape
sudo apt-get install libkf5kio-dev
sudo apt-get install libqt5webkit5-dev
sudo apt-get install extra-cmake-modules
sudo apt-get install libqt5svg5-dev
sudo apt-get install qtquickcontrols2-5-dev
sudo apt-get install qtbase5-private-dev
sudo apt-get install qtwebengine5-dev
```

下載專案
```
git clone https://github.com/nextcloud/desktop.git
```

進入專案
```
cd desktop
```

使用命令編譯並安裝 (也可以用qt5編譯並安裝)
```
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=~/nextcloud-desktop-client -DCMAKE_BUILD_TYPE=Debug

cmake --build build --target install
```

使用位置
```
如使用命令編譯並安裝，預設安裝在
cd ~/nextcloud-desktop-client。
如要開啟桌面版，則請運行
~/nextcloud-desktop-client/bin/nextcloud
或
~/desktop/build/bin/nextcloud
```