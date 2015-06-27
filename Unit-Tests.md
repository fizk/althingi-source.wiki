Just by pulling all dependencies down with _composer_, you can unit test the while system. 

## Test all
Navigate to the `tests` directory and run **phpunit** from there

```sh
cd Althingi/model/Althingi/tests
../vendor/bin/phpunit [enter]
```

Now open `Althingi/module/Althingi/docs/tests/report/index.html` to see coverage.

## Test each class.
When you are creating unit-tests it is good to run test on one class. For this: configure PHPStorm like so:
![screen shot 2015-06-27 at 2 38 54 pm](https://cloud.githubusercontent.com/assets/386336/8390482/a35c6a12-1cda-11e5-82f2-6132481e268c.png)

Now you can right-click on a TestCase and run it in PHPStorm
![screen shot 2015-06-27 at 2 48 16 pm](https://cloud.githubusercontent.com/assets/386336/8390508/981d2e60-1cdb-11e5-8887-d2224daae3a1.png)

See how wonderful that green line is
![screen shot 2015-06-27 at 2 44 05 pm](https://cloud.githubusercontent.com/assets/386336/8390504/70fb588e-1cdb-11e5-819c-513e92308877.png)

Setting PHPStorm up to run your unit tests means that you can use breakpoints in your unit-tests
![screen shot 2015-06-27 at 2 45 57 pm](https://cloud.githubusercontent.com/assets/386336/8390503/41f7f04c-1cdb-11e5-8492-67dd7b39e97a.png)