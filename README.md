# my-minisite

## 使ったコマンドと学んだこと

git init -b main, git add, git commit, git switch -c, git merge --no-ff, git status, git log --oneline --graph --all, git tag v1.0, git remote add origin, git push -u origin main, git push origin --all, git push origin --tags

ブランチを分けて作業するとmainを壊さずに進められることが分かった。普通にpushするだけだと他のブランチやタグは送られないので--allや--tagsが必要だった。index.htmlの同じ行をmainとfeature/footerで変更してコンフリクトを起こし、マーカーを消して直してからコミットして解消した。
