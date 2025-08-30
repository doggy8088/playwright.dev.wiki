1. 建立容器

     ```ps1
     docker run --name=playwrightdev -it -v playwright.dev:/app -p 3000:3000 --workdir=/app --entrypoint=bash node:20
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

3. 建置文件網站

     ```sh
     git clone https://github.com/doggy8088/playwright.dev.git -b zh-tw
     cd playwright.dev

     npm install

     SRC_DIR=../playwright npm run roll

     # 在本機預覽文件網站 (Port 3000)
     # 容器中必須調整 package.json 的 docusaurus start 命令才能讓 Host 主機連接到容器的 3000 Port
     # 新的指令: docusaurus start --host 0.0.0.0
     npm run start-nodejs

     # 編譯文件網站，會輸出到 /app/playwright.dev/build 目錄下
     npm run build

     # 把網站從本機跑起來
     npm run serve
     ```

4. 從本機將容器中的文件複製出來並上傳 GitHub Pages

     ```powershell
     cd G:\Projects
     Remove-Item -Path .\playwright.tw\ -Recurse -Force

     docker cp playwrightdev:/app/playwright.dev/build playwright.tw

     cd playwright.tw
     echo 'playwright.tw' | Out-File -Encoding ascii -Path CNAME
     echo 'www.playwright.tw' | Out-File -Encoding ascii -Path CNAME -Append

     git init -b main
     git add .
     git commit -m "Initial commit"
     git remote add origin https://github.com/doggy8088/playwright.tw.git
     git push --set-upstream origin main --force
     ```

5. 更新文件網站

    重新進入容器

    ```ps1
    docker start playwrightdev
    # docker attach playwrightdev

    docker exec -it playwrightdev bash
    ```

    更新儲存庫並重建文件網站

    ```sh
    cd /app/playwright.dev

    git switch main && git br -D zh-tw && git fetch && git switch zh-tw && npm run build
    ```

6. 檢驗網站是否包含無效的連結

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








# Playwright 的 Codegen 可能會失效的情境

1. 需要 hover 才能運作的選單
2. 網頁動畫導致截圖不正確
3. DOM 不可見的情況
4. 網頁中的 iframe
5. 被 Cloudflare 保護的網站
6. 需要登入的網站
7. 需要驗證碼的網站
8. 缺乏第三方系統 (API, DB, ...) 導致網站無法運作
