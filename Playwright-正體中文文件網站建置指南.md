1. 建立容器

     ```ps1
     docker run --name=playwrightdev -it -v playwright.dev:/app -p 3000:3000 --workdir=/app --entrypoint=bash node:22
     ```

2. 初始化容器環境

     ```sh
     alias ll='ls -laF'

     apt update && apt install -y vim

     CI=true npx @willh/git-setup

     git clone https://github.com/microsoft/playwright.git

     cd playwright && npm ci && npm run build
     npx playwright install-deps
     npx playwright install
     npm run doc
     cd ..
     ```

3. 準備翻譯文件

     ```sh
     git clone https://github.com/doggy8088/playwright.dev.git -b zh-tw-250830
     cd playwright.dev

     npm install

     # 準備要翻譯的內容
     # 這個動作會將官網最新版的文件複製到本機，此時才是最新版文件！
     SRC_DIR=../playwright npm run roll
     ```

     需要翻譯的檔案有：

     - src/pages/index.tsx

     - src/pages/community/conference-videos.tsx
     - src/pages/community/feature-videos.tsx
     - src/pages/community/learn-videos.tsx
     - src/pages/community/live-streams.tsx
     - src/pages/community/mcp-videos.tsx
     - src/pages/community/release-videos.tsx

     - src/data/ambassadors.tsx
     - src/data/conference-videos.tsx
     - src/data/feature-videos.tsx
     - src/data/learn-videos.tsx
     - src/data/live-streams.tsx
     - src/data/mcp-videos.tsx
     - src/data/release-videos.tsx
     - src/data/team.tsx
     - src/data/video-nav.tsx

     - community/0-welcome.mdx
     - community/ambassadors.mdx

     - nodejs/docs/*
     - nodejs/sidebars.js
     - nodejs/sidebarCommunity.js
     - nodejs/docusaurus.config.ts
     - nodejs/versioned_sidebars/version-stable-sidebars.json

     - python/docs/*
     - python/sidebars.js
     - python/sidebarCommunity.js
     - python/docusaurus.config.ts
     - python/versioned_sidebars/version-stable-sidebars.json

     - java/docs/*
     - java/sidebars.js
     - java/sidebarCommunity.js
     - java/docusaurus.config.ts
     - java/versioned_sidebars/version-stable-sidebars.json

     - dotnet/docs/*
     - dotnet/sidebars.js
     - dotnet/sidebarCommunity.js
     - dotnet/docusaurus.config.ts
     - dotnet/versioned_sidebars/version-stable-sidebars.json

     提示範本：

     ```txt
     Find all test-runners.mdx files and ensure that all human readable text has been completely translated to zh-tw.
     ```

     ```txt
     幫我找到所有 docusaurus.config.ts 程式，並將文字部分翻譯為 zh-tw
     ```

     ```txt
     Find all sidebars.js files and ensure that all "label" property has been completely translated to zh-tw.
     Find all sidebarCommunity.js files and ensure that all "label" property has been completely translated to zh-tw.
     ```

     ```txt
     請將所有 version-stable-sidebars.json 的 label 屬性都翻譯為 zh-tw
     ```

     ```txt
     幫我找到以下程式，並將文字的部分翻譯為 zh-tw
     - community/0-welcome.mdx
     - community/ambassadors.mdx
     - src/pages/community/conference-videos.tsx
     - src/pages/community/feature-videos.tsx
     - src/pages/community/learn-videos.tsx
     - src/pages/community/live-streams.tsx
     - src/pages/community/mcp-videos.tsx
     - src/pages/community/release-videos.tsx
     - src/data/ambassadors.tsx
     - src/data/conference-videos.tsx
     - src/data/feature-videos.tsx
     - src/data/learn-videos.tsx
     - src/data/live-streams.tsx
     - src/data/mcp-videos.tsx
     - src/data/release-videos.tsx
     - src/data/team.tsx
     - src/data/video-nav.tsx
     ```

     其他頁面都建議單頁一起翻譯

     ```txt
     每個檔案開始翻譯前，先閱讀並遵循根目錄 `ZHTW_DICT.md` 的「術語字典與風格指南」。

     請開始翻譯所有 protractor.mdx 頁面

     Don't forget to update TRANSLATION_TODO.md after translation done.

     Please double-check all the updated files. Ensure that each paragraph has been completely translated.
     ```

4. 本機測試文件網站

     ```sh
     # 在本機預覽文件網站 (Port 3000)
     # 容器中必須調整 package.json 的 docusaurus start 命令才能讓 Host 主機連接到容器的 3000 Port
     # 新的指令: docusaurus start --host 0.0.0.0
     sed -i 's/docusaurus start/docusaurus start --host 0.0.0.0/' package.json

     # 這個動作會將官網最新版的文件複製到本機，此時才是最新版文件！
     # 因為他一樣會去讀 SRC_DIR 環境變數，預設值為 ../playwright 所以檔案都會變英文版
     npm run start-nodejs
     npm run start-dotnet
     npm run start-java
     npm run start-python

     # 把網站從本機跑起來 (TODO: 此命令無法預覽網站)
     # npm run serve

     # 清空暫存檔
     npm run cleanup
     ```

5. 建置文件網站

     ```sh
     # 更新 GitHub Repo 近期的變更
     git pull --rebase

     # 可一個一個建置，便於發現問題。若有連結錯誤，可以在這時修正錯誤！
     #npm run build-nodejs
     #npm run build-python
     #npm run build-java
     #npm run build-dotnet

     # 編譯文件網站，會輸出到 /app/playwright.dev/build 目錄下
     npm run build
     ```

6. 從本機將容器中的文件複製出來並上傳 GitHub Pages

     ```powershell
     function Publish-PlaywrightTw {
          param(
               [string]$Destination = "G:\Projects",
               [string]$Container = "playwrightdev",
               [string]$RepoUrl  = "https://github.com/doggy8088/playwright.tw.git",
               [string]$Branch   = "main"
          )

          Set-StrictMode -Version Latest

          try {
               Push-Location -Path $Destination

               $target = Join-Path -Path $Destination -ChildPath "playwright.tw"

               if (Test-Path $target) {
                    Remove-Item -Path $target -Recurse -Force -ErrorAction Stop
               }

               docker cp "${Container}:/app/playwright.dev/build" "$target"

               Push-Location -Path $target

               'playwright.tw' | Out-File -Encoding ascii -FilePath CNAME
               'www.playwright.tw' | Out-File -Encoding ascii -FilePath CNAME -Append

               git init -b $Branch
               git add .
               git commit -m "Initial commit"
               git remote add origin $RepoUrl
               git push --set-upstream origin $Branch --force
          }
          catch {
               Write-Error $_.Exception.Message
          }
          finally {
               try { Pop-Location } catch {}
               try { Pop-Location } catch {}
          }
     }

     Publish-PlaywrightTw
     ```

7. 更新文件網站

    重新進入容器

    ```ps1
    docker start playwrightdev
    # docker attach playwrightdev

    docker exec -it playwrightdev bash
    ```

    更新儲存庫並重建文件網站

    ```sh
    cd /app/playwright.dev

    # 從 GitHub Repo 拉取新的變更回來
    git switch main && git br -D zh-tw-250830 && git fetch --all && git switch zh-tw-250830 && npm run build
    ```

8. 檢驗網站是否包含無效的連結

    ```ps1
    --verbose `
    -r 1 `
    -D all `

    docker run --rm -it -u 1000:1000 -v ${PWD}:/mnt ghcr.io/linkchecker/linkchecker:latest `
    -o none `
    --no-status `
    --ignore-url=http://localhost `
    --ignore-url=https://localhost `
    --ignore-url=https://example.com `
    --ignore-url=https://twitter.com `
    --ignore-url=https://github.com `
    --ignore-url=https://outlook.com `
    --ignore-url=https://bing.com `
    --ignore-url=https://aka.ms `
    --ignore-url=https://stackoverflow.com `
    --ignore-url=https://docs.microsoft.com `
    --ignore-url=https://docs.github.com `
    --ignore-url=https://developer.mozilla.org `
    --ignore-url=https://nodejs.dev `
    --no-warnings `
    --check-extern `
    --no-robots `
    -F "html/utf-8/linkchecker-playwright.tw.html" `
    -F "csv/utf-8/linkchecker-playwright.tw.csv" `
    --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/118.0.0.0 Safari/537.36" `
    https://playwright.tw/
    ```
