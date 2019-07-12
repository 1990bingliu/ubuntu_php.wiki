
### 通过变量来调用某个函数 [官方资料](https://www.php.net/manual/zh/function.call-user-func-array.php)
语法：`call_user_func_array ( callable $callback , array $param_arr ): mixed`


（1）普通使用：
```
           function testA($a, $b) {  
                echo $a; 
                echo $b; 
           } 
          call_user_func_array('testA', array("aaa", "bbb")); 
          //输出 aaa bbb
```
 
（2）调用类内部的方法：
```
         Class ClassA { 
                 function testC($b, $c) { 
                  $a = $b + $c; 
                  echo $a; 
                 } 
            } 

          call_user_func_array(array('ClassA','testC'), array("1", "2")); 
```
