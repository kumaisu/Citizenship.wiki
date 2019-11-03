# Citizenship Config  

## コンソールのログレベル設定  
　　max    ： 全てのログを表示する  
　　full   ： 重要なログを表示する  
　　normal ： 動作が認識するレベルで表示する(Default)  
　　none   ： 全く表示しない  
  
**Debug: normal**  

## MySQL設定  
**mysql:**  
　**host: localhost**  
　**port: 3306**  
　**database: Citizenship**  
　**username: root**  
　**password: password**  
  
## ランク設定  
WorldGuard に設定されているグループ名を正しく指定する事  
グループ名、昇格に必要な時間（ｈ）または日数（ｄ）  
最終ランクの昇格時間はゼロに設定する  
  
**Rank:**  
　**- NewFace,24,h**  
　**- Civilian,100,d**  
　**- Citizen,200,H**  
　**- Nation,500,D**  
　**- Uiverse,0,E**  
  
## 降格判定日数  
ゼロならば、降格判定しない  
  
**Demotion: 10**  
  
## 昇格時Broadcastアナウンス
昇格した際、ログインしているプレイヤーに対してアナウンスを実施するか  
  
**PlayerBroadcast: false**  
  
## 牢獄の設定  
### 権限剥奪時のグループ名  
WorldGuardに設定しているもの  
  
**PrisonGroup: Prisoner**  
### 剥奪解除に必要な時間（日数）  
ゼロの時、自動釈放は行わない  
**PenaltyTime: 1**  
### 牢獄エリアの座標  
**Prison:**  
　**enable: true**  
　**world: world**  
　**x: 0.0**  
　**y: 0.0**  
　**z: 0.0**  
　**yaw: 0.0**  
　**pitch: 0.0**  
### 釈放時の転送座標  
**Release:**  
　**enable: true**  
　**world: world**  
　**x: 0.0**  
　**y: 0.0**  
　**z: 0.0**  
　**yaw: 0.0**  
　**pitch: 0.0**  
### イエローカード設定
**AutoJail: 10**  
イエローカード10枚で投獄処理を実施  
**Aleart:**  
**- /OP**  
**- /GAMEMODE**  
対象となるコマンドを記載､文字が含まれていると判定してしまうので文頭のスラッシュ等は入れた方が確実に判定できます。  
