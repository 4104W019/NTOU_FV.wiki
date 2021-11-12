
# Stressing test (2021-11-13)

## 待測程式

```c++
static int http_get(int s, char *path, int path_len)
{
        int fd, len;
        char buf[4096];

        if (path_len == 0)
                goto not_found;
        //fprintf(stderr, "PTM:%s %d(%s)\n", __FUNCTION__, __LINE__, path);
        if (strcmp(path, "/") == 0)
                strcpy(path, "index.html");
        //fprintf(stderr, "PTM:%s %d\n", __FUNCTION__, __LINE__);
        if (*path == '/')
                path++;
        if ((fd = open(path, O_RDONLY)) == -1)
                goto not_found;

        http_puts(s, "HTTP/1.1 200 OK\r\n");
        http_puts(s, "Connection: close\r\n");
        http_puts(s, "Content-Type: text/html\r\n\r\n");
        while ((len = read(fd, buf, sizeof(buf))) > 0) {
                http_send(s, buf, len);
        }
        close(fd);
        return 0;
not_found:
        http_puts(s, "HTTP/1.1 404 Not Found\r\n\r\n");
        return -1;
}

#define MAX_PATH_LEN    24
int StressTesting::testStressTesting(char *url, int path_len)
{
    char path[MAX_PATH_LEN];

    if (path_len >  MAX_PATH_LEN)
        return -1;
    if (url == NULL)
        return -1;
    strncpy(path, url, MAX_PATH_LEN - 1);
    return http_get(2 /* @stderr */, path, path_len);
}

```

## 測式程式

```C++

void FormalVerification::HW3_stress_test_data()
{
    struct patten{
        const char *desc;
        const char *path;
        int except;
    } ps [] = {
        {"Zero length", "", -1},
        {"Min", "/", 0},
        {"standard","/index.html", 0},
        {"Max","XXXXXXXXXXXXXXXXXXXXXXXX", -1},
        {NULL, NULL, 0}
    }, *p = ps;

    QTest::addColumn<QString>("path");
    QTest::addColumn<int>("path_len");
    QTest::addColumn<int>("except");

    for (; p->desc != NULL; p++)
        QTest::newRow(p->desc)    << p->path   << (int)strlen(p->path) << p->except;

}
void FormalVerification::HW3_stress_test()
{
    QFETCH(QString, path);
    QFETCH(int, path_len);
    QFETCH(int, except);

    StressTesting http_get;
    printf("Now Test: (%s) input :%s epect: %d\n", QTest::currentDataTag(), path.toLocal8Bit().data(), except);

    QCOMPARE(except, http_get.testStressTesting((char *) path.toLocal8Bit().data(), path_len));
}
```

程式測式項目
* 空指標
* 長度為0
* 最小輸入
* 最大輸入
* 有效值
* 無效值

## 執行輸出


>Homework $ ./Homework
```
PASS   : FormalVerification::HW3_stress_test(現在測式:(  空指標), 輸入字串:(null), 輸入長度(0), 期望輸出(-1) 實際輸出(-1))
PASS   : FormalVerification::HW3_stress_test(現在測式:( 長度為0), 輸入字串:(), 輸入長度(0), 期望輸出(-1) 實際輸出(-1))
PASS   : FormalVerification::HW3_stress_test(現在測式:( 最小輸入), 輸入字串:(/), 輸入長度(1), 期望輸出(0) 實際輸出(0))
PASS   : FormalVerification::HW3_stress_test(現在測式:( 最大輸入), 輸入字串:(XXXXXXXXXXXXXXXXXXXXXXXXXX), 輸入長度(26), 期望輸出(-1) 實際輸出(-1))
PASS   : FormalVerification::HW3_stress_test(現在測式:(  有效值), 輸入字串:(/index.html), 輸入長度(11), 期望輸出(0) 實際輸出(0))
PASS   : FormalVerification::HW3_stress_test(現在測式:(  無效值), 輸入字串:(/unkown.html), 輸入長度(12), 期望輸出(-1) 實際輸出(-1))
```

## Coverage Report


![coverage 100%](https://github.com/4104W019/NTOU_FV/blob/HW3/Homework/HW3/Doc/HW3-Coverage.png)