共同作業においてgithub上で管理したくないものを弾く仕組み。
実装を開始する前に設定を済ませておくこと。

- github上でWebContentと同階層にgitignoreを作成。
    1. 下記textファイルを`.gitignore`に名前変更、すべてのテキストとして保存。
        [gitignore.txt](https://github.com/r-yoshioka/ShoppingSite2022/files/8947650/gitignore.txt)
    2. 「Add File」→「Upload Files」で.gitignoreファイルをアップロード。
    3. コミット、マージで完了。

- 特定ファイルがgitignoreから漏れてしまった状態で実装に入ってしまった場合
    * 該当ファイルをまだ誰もプッシュしていない場合 
        1. WebContent/.gitignoreを表示。
        2. 右上ペンマーク「Edit this file」から漏れたファイル拡張子、もしくはファイル名を記述。
        3. コミット、マージで完了。

    * 該当ファイルをプッシュしてしまい競合が起きた場合 
        一度git管理下に置いてしまったファイルは後からgitignoreに追加記述をしても効果がないのでgitの管理下から外す必要がある。
        1. Eclipseでターミナルを起動。[参考](https://www.gwtcenter.com/invoke-cmd-on-eclipse-project)
        2. `$ git rm -r --cached [ファイル名]`管理下から外したいファイルのキャッシュを削除する。[参考](https://qiita.com/kohei_wd/items/f1d224c9257d1e242b58)  
        この時`--cached`を外してしまうとファイルそのものが消えるので注意。
        3. Eclipse上で「ステージされた変更」に該当ファイルが入るのでコミット、プッシュをする。
        4. githubでプルリクを確認。  
            .gitignoreの変更と、該当ファイルの管理排除の差分が出るため確認しマージ。
        5. 作業者全員プルし競合があった場合修正、コミットプッシュを行う。  
            プッシュを行ってもgitignoreが差分を弾くため競合は起きない。