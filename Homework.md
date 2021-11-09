Welcome to the NTOU_FV wiki!

每個作業的測試目標涵蓋率要到100%  (testing criteria coverage 100%)
使用最少個測試案例達到測試目標涵蓋率100%

## 3 Stress Testing coverage

See Page 50.
要求

值(int)要
* 極大
* 極小
* 很多??? eg: Many User, large file.

要求string(point)
* 空(null)
* 無效指標，不能crash，要能判斷
* 非常長的字串

## 問題:
就經驗上，C沒有可以提供檢查指標的API.
https://stackoverflow.com/questions/1576300/checking-if-a-pointer-is-allocated-memory-or-not
