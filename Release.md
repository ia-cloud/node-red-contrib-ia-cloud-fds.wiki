# Release

* ステージに何も無いことを確認
* mainブランチにいることを確認
* npm version patch  
  (バージョンはアップする方法によってgit version minorなど適宜)  
* npm login
* npm publish --access public
* git push origin --tags
