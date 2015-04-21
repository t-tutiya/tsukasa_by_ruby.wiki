Welcome to the tsukasa wiki!

「司」の仕様をまとめていきます（暫くはメモです）

..仕様：次のスクリプトファイルをいつ読むのか（ＦＩＸ）

・command_take_tokenでstopを検出したらコマンドを終了する
・sleepから回復するタイミングでtake_tokenをsendする
・ひとまず運用回避でファイルの末端にpause/stopコマンドを主導で挿入する
・take_tokenはstop時＆script_storageパース終了時にはtake_tokenをコマンドリストから外す
