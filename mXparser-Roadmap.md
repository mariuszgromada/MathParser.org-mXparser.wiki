<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-5','auto');ga('send','pageview');</script>
<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-6','auto');ga('send','pageview');</script>
<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-7','auto');ga('send','pageview');</script>
<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create','UA-69006770-8','auto');ga('send','pageview');</script>
![mXparser icon](http://mathparser.org/wp-content/uploads/2016/01/MathParser-org-mXparser-logo-java-csharp.jpg)
# MathParser.org - mXparser roadmap

1. Introducing **recursive counter** when performing recursion on user defined functions. Currently number of recursion steps is limited by the available stack size. Recursive counter implementation will require passing through internal methods some object holding counter increased every time when recursion step was made. Additionally there should be default parameter, and the method to change the default value.
2. Testing and releasing the **library for the Android Dalvik**
3. Introducing **new form of the der(f(x), x)** operator - new form **der(f(x), x, x0)**. Currently to get the derivative at some point you need to set the value of the argument x.
4. Introducing **new multiplication operator**, currently multiplication is done through '*', planned functionality assumes for the known tokens 'a', 'b', 'c' the string 'abc' will be interpreted as 'a*b*c'.
5. Adding new functions: sgn, isPrime, isEven, isOdd, round, rand,...
6. Changing '%' - currently it is modulo operator, but will be changed to percentages.

##### Best regards
##### Mariusz Gromada


