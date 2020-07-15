nGrinder has supported [user defined statistic](https://github.com/naver/ngrinder/wiki/User-defined-statistic-in-nGrinder). But, there was only one field, user defined chart, can be set.  
Since nGrinder 3.5.0, we provide multiple user defined statistics.

```groovy
@RunWith(GrinderRunner)
class TestRunner {

    public static GTest test
    public static Random random

    @BeforeProcess
    public static void beforeProcess() {
        test = new GTest(1, "Test1")
        random = new Random()

        grinder.statistics.registerSummaryExpression("User_defined", "(+ userLong0(+ (count timedTests)))")
        grinder.statistics.registerSummaryExpression("User_defined_Random_Max_1000", "(+ userLong1(+ (count timedTests)))")
        grinder.statistics.registerSummaryExpression("User_defined_Random_Max_5000", "(+ userLong2(+ (count timedTests)))")
        grinder.statistics.registerSummaryExpression("User_defined_Random_Max_10000", "(+ userLong3(+ (count timedTests)))")
    }

    @BeforeThread 
    public void beforeThread() {
        test.record(this, "test")
        grinder.statistics.delayReports=true;
    }

    @Test
    public void test(){
        sleep(100);
        grinder.statistics.forCurrentTest.setLong("userLong0", random.nextInt(3000));
        grinder.statistics.forCurrentTest.setLong("userLong1", random.nextInt(1000));
        grinder.statistics.forCurrentTest.setLong("userLong2", random.nextInt(5000));
        grinder.statistics.forCurrentTest.setLong("userLong3", random.nextInt(10000));
    }

}
```

you can see the chart for user defined statistics in the detailed report.

<img width="750" src="assets/multiple-user-defined-statistic-2.png">

> Result ​​may differ depending on the expression and test settings. See [the grinder statistic document](http://grinder.sourceforge.net/g3/script-javadoc/net/grinder/script/Statistics.html) for more detail.


