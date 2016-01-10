<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-5','auto');ga('send','pageview');</script>
<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-6','auto');ga('send','pageview');</script>
<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-7','auto');ga('send','pageview');</script>
<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-8','auto');ga('send','pageview');</script>
![mXparser icon](http://mathparser.org/wp-content/uploads/2016/01/MathParser-org-mXparser-logo-high-speed.jpg)
### mXparser performance tests and comparison between JAVA and .NET

* Windows 10 64 bit
* Pentium (R) Dual-Core E5300 2.6 Ghz - but OC to 3.5 GHz
* 4GB RAM DDR2
* Java version - 1.8.0_66
* .NET version - 4.0.30319
* MONO version - 4.2.1

| Test Id | Performed opereation / Task | Iterations [#] | JAVA  - Iter / sec| .NET - Iter / sec | MONO - Iter / sec | Test description |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| 0 |  2+3 | 20 m | 5.3 m/s | 2.6 m/s | 1.3 m/s |  Simple calculations - addition. Expression created once. Iteration: repeatedly recalculated same expression. |
| 1 |  2*3 | 20 m | 5.5 m/s | 2.6 m/s | 1.3 m/s |  Simple calculations - multiplication. Expression created once. Iteration: repeatedly recalculated same expression. |
| 2 |  2/3 | 20 m | 5.3 m/s | 2.5 m/s | 1.3 m/s |  Simple calculations - division. Expression created once. Iteration: repeatedly recalculated same expression. |
| 3 |  2^3 | 20 m | 4.0 m/s | 2.2 m/s | 1.2 m/s |  Simple calculations - power. Expression created once. Iteration: repeatedly recalculated same expression. |
| 4 |  sin(3) | 20 m | 3.1 m/s | 1.5 m/s | 0.9 m/s |  Simple calculations - sinus. Expression created once. Iteration: repeatedly recalculated same expression. |
| 5 |  2+3+4 | 20 m | 2.9 m/s | 1.2 m/s | 0.6 m/s |  Simple calculations - 2 additions. Expression created once. Iteration: repeatedly recalculated same expression. |
| 6 |  2+3+4+5 | 20 m | 1.9 m/s | 0.8 m/s | 0.4 m/s |  Simple calculations - 3 additions. Expression created once. Iteration: repeatedlyrecalculated same expression. |
| 7 |  2+(3+4)+5 | 20 m | 1.4 m/s | 0.6 m/s | 0.3 m/s |  Simple calculations - 3 additions + 1 parenthesis. Expression created once. Iteration: repeatedly recalculated same expression. |
| 8 |  (2+3)+(4+5) | 20 m | 1.1 m/s | 0.5 m/s | 0.3 m/s |  Simple calculations - 3 additions + 2 brackets. Expression created once. Iteration: repeatedly recalculated same expression. |
| 9 |  2+(3+(4+5)) | 20 m | 1.1 m/s | 0.5 m/s | 0.3 m/s |  Simple calculations - 3 additions + 2 brackets. Expression created once. Iteration: repeatedly recalculated same expression. |
| 10 |  sin(2+(3*4)^2)/10 | 20 m | 723 th/s | 342 th/s | 189 th/s |  Combination of different operations. Expression created once. Iteration: repeatedly recalculated same expression. |
| 11 |  2+x | 20 m | 4.6 m/s | 2.5 m/s | 1.3 m/s |  Simple calculations - addition with argument. Expression created once, containing argument 'x'. Iteration: argument value is being modified (increased), then expression is recalculated |
| 12 |  3*f(x.y)-(2*x+3*y) | 2 m | 111 th/s | 176 th/s | 97 th/s |  User defined function f(x,y)=3*x+4*y. Expression &Function created once, containing argument 'x'. Iteration: argument value is being modified (increased), then expression is recalculated |
| 13 |  Constant c = new Constant("c". 5) | 1 m | 982 th/s | 724 th/s | 446 th/s |  Creating constants: Iteration: Constant c = new Constant("c", 5) |
| 14 |  Constant c = new Constant("c=5") | 100 th | 7.9 th/s | 1.3 th/s | 0.8 th/s |  Creating constants: Iteration: Constant c = new Constant("c=5") |
| 15 |  Argument x = new Argument("x". 5) | 1 m | 998 th/s | 644 th/s | 451 th/s |  Creating arguments: Iteration: Argument x = new Argument("x", 5) |
| 16 |  Argument x = new Argument("x=5") | 100 th | 8.6 th/s | 1.3 th/s | 0.8 th/s |  Creating arguments: Iteration: Argument x = new Argument("x=5") |
| 17 |  Function f = new Function("f". "x+y". "x". "y") | 1 m | 320 th/s | 196 th/s | 137 th/s |  Creating functions: Iteration: Function f = new Function("f", "x+y", "x", "y") |
| 18 |  Function f = new Function("f(x.y)=x+y") | 100 th | 5.0 th/s | 1.1 th/s | 3.5 th/s |  Creating functions: Iteration: Function f = new Function("f(x,y)=x+y") |
| 19 |  Expression e = new Expression("sin(2+(3*4)^2)/10") | 1 m | 10.0 m/s | 4.7 m/s | 2.7 m/s |  Creating expressions: Iteration: Expression e = new Expression("sin(2+(3*4)^2)/10") |
| 20 |  Expression e = new Expression("sin(2+(3*4)^2)/10") | 100 th | 1.1 th/s | 0.2 th/s | 0.5 th/s |  Creating expressions + checking syntax: Iteration: Expression e = new Expression("sin(2+(3*4)^2)/10") |


### You can run your own performance tests

#### JAVA:

    java -cp mxparser.jar org.mariuszgromada.math.mxparser.regressiontesting.PerformanceTests

#### .NET - from the PowerShell

    [Reflection.Assembly]::LoadFile("full\exact\path\to\mxparser.dll")
    [org.mariuszgromada.math.mxparser.regressiontesting.PerformanceTests]::Start()

#### Enjoy!
##### Best regards - Mariusz Gromada