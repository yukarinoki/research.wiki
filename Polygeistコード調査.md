
## tools/cgeist/driver.cc
driver.ccの役割は、Polygeistのcgeistツールを実行する際のコンパイル処理の管理です。このファイルは、入力されたコマンドライン引数を解析し、適切なコンパイル・リンク・エラーハンドリングを行います。

-cc1が指定されている場合は、直接コンパイルを実行するためにExecuteCC1Toolを呼び出します。-cc1はLLVM Clangでフロントエンドを直接呼び出すための引数

driver->ExecuteCompilation(*compilation, FailingCommands)によってコンパイル