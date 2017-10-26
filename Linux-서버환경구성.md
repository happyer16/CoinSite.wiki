* **Window에서 돌 던 코드가 Linux에서 안돈다?**
  * 에러 로그 
    * /node_modules/express/lib/router/index.js:458 throw new TypeError<br/>
             ('Router.use() requires a middle ware function but got a ' +gettype(fn))
  * 해결
    * routes경로에 있는 js파일들 마지막에 module.exports = router; 
    * TODO 무슨 차이인지 공부 필요

* **npm install할 때 권한 문제들**
  * 해결 
    * sudo chown -R develop (문제가 된 경로)