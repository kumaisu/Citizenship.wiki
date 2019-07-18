※評価時間とは  
　　ランク１に設定された時間からの接続合計時間です  
  
・プレイヤーランクを初期化する  
**/ranks initialize [player name]**  
評価時間の初期化、グループ設定の初期化を行います  
  
・プレイヤーを昇格させる  
**/ranks promorion [player name]**  
評価時間の再計算はされません
次の昇格に必要な時間が増えます
  
・プレイヤーを降格させる  
**/ranks demorion [player name]**  
降格した場合、評価時間はリセットされ、次のランクまでの適正な時間へは再計算されません
再度次のランクへ昇格する場合は、ランク１からの合計時間が必要になります
  
・プレイヤーを投獄する  
**/jail [player name] [reason]**  
  
・プレイヤーを釈放する  
**/jail [player name] release**  
強制的にランク１に設定され、評価時間もリセットされます  
  
・指定プレイヤーの経過時間をチェックする  
**/ranks time [player name]**  
  
・config.yml をリロードする  
**/ranks Reload**  

・コンフィグ設定を確認する  
**/ranks Status**  

・コンソールへのログレベルを変更する  
**/ranks Console [max/full/normal/none]**  
  
