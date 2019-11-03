※評価時間とは  
　　ランク１に設定された時間からの接続合計時間です  
  
COMMAND|Description  
---|---  
ranks initialize [player name]|評価時間の初期化、グループ設定の初期化を行います  
ranks promorion [player name]|プレイヤーを昇格させる (※1)
ranks demorion [player name]|プレイヤーを降格させる (※1)
ranks time [player name]|指定プレイヤーの経過時間をチェックする
ranks Reload|config.yml をリロードする
ranks Status|コンフィグ設定を確認する
ranks Console [max/full/normal/none]|コンソールへのログレベルを変更する
ranks addplayer [player name]|プレイヤーの強制登録 (通常は使用しない)
ranks getuuid [player name]|プレイヤーのUUIDを閲覧する
  
※1昇格降格に際して、評価時間の再計算はされません
  
COMMAND|Description  
---|---  
jail u:player name [r:reason]|プレイヤーを投獄する
jail release u:player name|プレイヤーを釈放する (強制的にランク１に設定され、評価時間もリセットされます)
jail list|投獄中のプレイヤー一覧
jail alllist|投獄理由の一覧
jail change i:ID r:reason|投獄理由の変更
jail info u:player name|指定プレイヤーの状況表示

COMMAND|Description  
---|---  
yellow list [u:player name] [d:date] [l:line]|イエローカード一覧
yellow reset [u:player name]|カードのリセット