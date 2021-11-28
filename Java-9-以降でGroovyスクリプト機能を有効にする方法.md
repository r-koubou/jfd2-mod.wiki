追加のコマンドラインオプション(JVM引数) を指定することで Groovy スクリプト機能が動作するようになる。

### 背景

Java 9 以降、セキュリティ(Jigsaw)の関係上、以下のオプションをコマンドラインオプションに指定する必要がある。

```bash
--add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED
```

### 例

```bash
java --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED -jar -jar jfd2-1.01-mod2-jar-with-dependencies.jar
```
