Welcome to the fe wiki!

# 自分用メモ

## Python

* タブはスペース8文字として認識される

### Boost.Python

* `C1189	#error:  "Mixing a dll boost library with a static runtime is a really bad idea..."` が出るときは、 `#define BOOST_PYTHON_STATIC_LIB` をincludeの前に書く。

* いろいろ警告が出るので以下のように書いたほうが良いか

```c
#pragma warning (push)
#pragma warning(disable: 4100)
#pragma warning(disable: 4127)
#pragma warning(disable: 4244)
#define BOOST_PYTHON_STATIC_LIB
#include <boost/python.hpp>
#pragma warning(pop)
```

## Android
Android Studioでやってみる。[ここ](http://www.gaprot.jp/pickup/android-ide/vol3/)に従ってJDK7とAndroid Studioをインストール。JDKはCPUとPSUの二種類あるが、ひとまずはCPUでよいようだ。
