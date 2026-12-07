# LifeOS Dummy Repo — iCloud × Git 實驗場

模擬 life-os 架構的測試 repo：文字檔進 git（→ GitHub → Pi5/Hetzner），PDF 被 gitignore（只在 iCloud 工作目錄，跟 life-os 的講義一樣）。

## 檔案地圖

| 檔案 | git | iCloud 同步 |
| ---- | --- | ----------- |
| README.md / journal/*.md | ✅ | ✅ |
| lecture/pdf/*.pdf | ❌ gitignore | ✅ |
| 0_inbox/ | ❌ gitignore | ✅ |
| .obsidian/、.git/ | ❌ gitignore | ❓（本實驗要觀察的重點） |

## 觀察重點

1. iPhone Files app → iCloud Drive → life-os-dummy：文字和 PDF 都看得到嗎？
2. Working Copy 從 GitHub clone：只有文字檔（PDF 不會在——它們不走 git）
3. Working Copy edit → commit → push 之後，Mac `git pull`，iCloud 資料夾會不會跟著更新？
4. 反向：iPhone 直接改 iCloud 資料夾裡的檔案 → Mac `git status` 應該看到 working tree 有改動
